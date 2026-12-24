# mcp.bamf.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/mcp.bamf.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://mcp.bamf.ai` | 225 | [`d0619d37a60b`](bcec739ff4350c4ddf27.json) | 2026-12-24 |

## Tools at `https://mcp.bamf.ai`

- `bamf_add_brand_font`: `Add a font file to a creator's brand fonts. When a design uses a font the creator has, upload it here and use it by name; never substitute…`
- `bamf_add_knowledge_doc`: `Add a knowledge or memory document to a creator space. API documentation: https://bamf.ai/docs/mcp/overview`
- `bamf_add_likeness_photo`: `Save a photo of the creator to their likeness library from an HTTPS URL or a data URL, then label it. Always persist any creator photo you…`
- `bamf_add_media`: `Register an external media URL as a BAMF media asset. API documentation: https://bamf.ai/docs/mcp/overview`
- `bamf_add_memory`: `Add a short durable memory to the creator's knowledge base.`
- `bamf_admit_outreach_campaign_execution`: `Admit the exact queued campaign into executing state after rechecking current list, connector, fingerprint, and approval, returning canonic…`
- `bamf_advance_onboarding`: `Finish or skip one BAMF Bot setup step and save it on the same record as the web onboarding, so the person can continue on bamf.ai or here.…`
- `bamf_animate_design`: `Animate a post's design into a motion GIF, rendered on BAMF's servers (headless Chrome frames at 20 fps, then MP4 and GIF). Three modes: st…`
- `bamf_approve_outreach_campaign`: `Approve the exact prepared campaign fingerprint until an explicit expiry. Approval alone never queues or sends.`
- `bamf_archive_profile_package`: `Archive a saved Profile Studio package after exact approval. Archive is reversible through update_profile_package and never changes LinkedI…`
- `bamf_attach_walkthrough_video`: `Play a walkthrough video on a hub resource or skill page of the same workspace (it shows above the page's email gate), or remove it with de…`
- `bamf_boost_post`: `Apply engagement boost to a post. Published posts boost immediately; scheduled posts are armed for publish time. Requires the posts:boost s…`
- `bamf_build_growth_plan`: `Build or refresh a client's private growth plan page from the BAMF client growth plan template (the same page BAMF's team publishes on site…`
- `bamf_build_top_creator_list`: `Build a ranked list of the top LinkedIn creators whose audiences overlap a client's buyers, saved in the creator's BAMF.ai CRM as a list of…`
- `bamf_cancel_job`: `Cancel a queued or running BAMF async job.`
- `bamf_cancel_outreach_campaign`: `Cancel a prepared, approved, or queued campaign without invoking a provider.`
- `bamf_cancel_outreach_discovery`: `Request cancellation of one scoped outreach discovery session. This cancels discovery only and never mutates a provider campaign.`
- `bamf_check_linkedin_session`: `Check a client's LinkedIn login status in BAMF Connect and Multilogin. Agency staff keys only. Read-only.`
- `bamf_create_client_access_link`: `Create a one-time client access link (7 days) plus a short ready-to-paste message for SMS, WhatsApp, email or Slack. The client opens it to…`
- `bamf_create_client_task`: `Create a shared client task (agency team or its bots only). It shows in the client's Asks and syncs to the BAMF OS Notion Tasks database. P…`
- `bamf_create_idea`: `Create a content idea for a creator space.`
- `bamf_create_interview_link`: `Create a secure hosted content-interview link for a creator. It returns ready-to-share copy for BAMF.ai, Slack, WhatsApp, or another connec…`
- `bamf_create_interview_transcript`: `Save an interview transcript as a BAMF knowledge document and optionally queue interview-specific knowledge processing.`
- `bamf_create_job`: `Create an async BAMF generation/research job. Prefer typed tools such as generate_post, run_research, generate_image, and generate_carousel…`
- `bamf_create_media_folder`: `Create a Media Library folder for a creator space after user approval.`
- `bamf_create_post_draft`: `Create a draft post for a creator space after the user approves exact content. Raw drafts automatically queue a full-context copy pass (cre…`
- `bamf_create_post_request`: `Create a client post request: the BAMF team drafts it into the client's Notion content approval board (status "Post request") and is pinged…`
- `bamf_create_profile_package`: `Save a new versioned Profile Studio package after exact user approval. This reversible BAMF record write does not apply changes or publish…`
- `bamf_create_roadmap_item`: `File a feature request or bug report on the BAMF.ai board as the signed-in user. It stays private until the BAMF.ai team reviews and publis…`
- `bamf_create_site_project`: `Create a client project destination for site artifacts. Requires sites:write; supply title and agent_lanes in params.`
- `bamf_create_video_project`: `Create a Video Studio project (viral_repurpose or talking_head) and return the artifact the BAMF work pane opens.`
- `bamf_create_voice_note`: `Speak a script in the creator's own ElevenLabs voice (newest model) and return a short bamf.ai/vn link that previews in iMessage, WhatsApp,…`
- `bamf_create_walkthrough_video`: `Make a draft walkthrough video: a screen recording of a page narrated in the creator's own voice clone (static photo, no AI face), with a s…`
- `bamf_create_x_post_draft`: `Create an X-native draft after exact approval. Use for single X posts, threads, image posts, long-form X drafts, and resource/DM campaign d…`
- `bamf_decide_client_approval`: `Record a client decision on an approval request: approved, changes_requested (comment required) or rejected; team members may only resubmit…`
- `bamf_delete_post`: `Delete a normal BAMF content post.`
- `bamf_design_post`: `Designing in the background: picks an approved reference, writes slot copy from the post, places the creator's real photo and official app…`
- `bamf_duplicate_profile_package`: `Duplicate a saved Profile Studio package as a draft variation after exact approval. This is reversible and never applies the variation to L…`
- `bamf_edit_carousel_slide`: `Edit ONE slide of an existing carousel post in place, the same as asking the in-app BAMF Bot to change one slide. Pass title/body/cta/conte…`
- `bamf_edit_post`: `Patch an existing draft or scheduled post after the user approves exact edits. Supports first comments (first_comment for LinkedIn/Instagra…`
- `bamf_edit_post_image`: `Edit the post's CURRENT image in place (same path as the in-app chat image edit). Default keeps everything else the same; brand marks are l…`
- `bamf_ensure_proxy`: `Ensure a client's cloud-browser profile has a residential proxy (attaches one when missing, no-op when healthy). BAMF platform admin only.…`
- `bamf_estimate_boost`: `Estimate the projected first-wave reach (people, reactions, comments) for boosting a creator's post.`
- `bamf_find_competitor_ads`: `List the longest-running competitor ads (Meta, LinkedIn, TikTok) already tracked in the creator's workspace: advertiser, headline, copy, fo…`
- `bamf_find_funnel_examples`: `Find top AI-tagged example posts for a funnel stage (and optional format) to model a draft on: inspiration library (by likes), or post temp…`
- `bamf_finish_draft`: `Finish a draft before it is shown for approval: review the whole draft end to end (every platform version, tweet, slide and image) for cohe…`
- `bamf_follow_creator`: `Follow a creator profile in a workspace.`
- `bamf_generate_carousel`: `STYLE CARDS FIRST: before the first visual of a request, call bamf_list_style_options and show the user the 4 options as a labelled 2x2 of…`
- `bamf_generate_carousel_pdf`: `Convert existing slide image URLs into a LinkedIn-ready carousel PDF and optionally attach it to a post.`
- `bamf_generate_ideas`: `Generate evidence-backed creator post ideas with source labels, why-now context, creator fit, and confidence. External research is adaptive…`
- `bamf_generate_image`: `STYLE CARDS FIRST: before the first visual of a request, call bamf_list_style_options and show the user the 4 options as a labelled 2x2 of…`
- `bamf_generate_post`: `Generate post concepts and a reviewable draft candidate from BAMF unified creator context. Defaults to LinkedIn; pass platform=x for X-nati…`
- `bamf_generate_post_edit`: `Generate a reviewable edit proposal, quality audit, deterministic quality comparison, and PATCH payload for a draft, scheduled post, or rou…`
- `bamf_generate_video`: `STYLE CARDS FIRST: before the first visual of a request, call bamf_list_style_options and show the user the 4 options as a labelled 2x2 of…`
- `bamf_generate_video_script`: `Read the video script brief for a project, or save the approved script, burned-in caption, and post copy back onto it.`
- `bamf_generate_x_post`: `Generate X-native single posts, threads, image posts, resource/auto-DM posts, long-form X posts, replies, quotes, or bookmark remixes from…`
- `bamf_get_agent_capabilities`: `Return the current BAMF app/Stack/API/MCP workflow capability map, safety contract, skill routing, and preferred tools. Use this before pla…`
- `bamf_get_agent_creator_context`: `Return a versioned, positive-projection creator context for the server-authorized creator space.`
- `bamf_get_agent_identity`: `Return the authenticated BAMF actor identity through the canonical server-resolved authority path.`
- `bamf_get_analytics_summary`: `Get LinkedIn Late-authoritative analytics totals for a creator space. Pass platform=x or use bamf_get_x_analytics_summary for X metrics.`
- and 165 more in [bcec739ff4350c4ddf27.json](bcec739ff4350c4ddf27.json)

## Changes

- 2026-12-24: [count changed, description changed, tool added](../../deltas/2026-12-24/bcec739ff4350c4ddf27.json): `1 tool(s) added; 1 field(s) changed; signals: length_more_than_doubled`
- 2026-12-19: [count changed, description changed, schema changed, tool added](../../deltas/2026-12-19/bcec739ff4350c4ddf27.json): `5 tool(s) added; 25 field(s) changed; signals: imperative_language_introduced, length_more_than_doubled` **(notable)**
- 2026-12-18: [count changed, description changed, schema changed, tool added](../../deltas/2026-12-18/bcec739ff4350c4ddf27.json): `1 tool(s) added; 3 field(s) changed; signals: length_more_than_doubled`
- 2026-12-17: [count changed, description changed, tool added](../../deltas/2026-12-17/bcec739ff4350c4ddf27.json): `2 tool(s) added; 2 field(s) changed; signals: length_more_than_doubled`
- 2026-12-13: [count changed, schema changed, tool added](../../deltas/2026-12-13/bcec739ff4350c4ddf27.json): `7 tool(s) added; 5 field(s) changed; signals: length_more_than_doubled`
- 2026-12-12: [count changed, tool added, tool removed](../../deltas/2026-12-12/bcec739ff4350c4ddf27.json): `209 tool(s) added; 183 tool(s) removed; signals: imperative_language_introduced, url_introduced` **(notable)**
- 2026-12-11: [description changed](../../deltas/2026-12-11/bcec739ff4350c4ddf27.json): `1 field(s) changed, wording only; signals: length_more_than_doubled`
- 2026-12-10: [description changed, schema changed](../../deltas/2026-12-10/bcec739ff4350c4ddf27.json): `15 field(s) changed`
- 2026-12-05: [count changed, tool added](../../deltas/2026-12-05/bcec739ff4350c4ddf27.json): `3 tool(s) added`
- 2026-12-03: [schema changed](../../deltas/2026-12-03/bcec739ff4350c4ddf27.json): `3 field(s) changed`
- 2026-11-22: [description changed](../../deltas/2026-11-22/bcec739ff4350c4ddf27.json): `1 field(s) changed`
- 2026-11-21: [count changed, description changed, schema changed, tool added](../../deltas/2026-11-21/bcec739ff4350c4ddf27.json): `1 tool(s) added; 19 field(s) changed; signals: length_more_than_doubled`
- 2026-11-19: [description changed, schema changed](../../deltas/2026-11-19/bcec739ff4350c4ddf27.json): `10 field(s) changed; signals: imperative_language_introduced` **(notable)**
- 2026-11-18: [count changed, tool added](../../deltas/2026-11-18/bcec739ff4350c4ddf27.json): `2 tool(s) added`
- 2026-11-13: [count changed, description changed, schema changed, tool added](../../deltas/2026-11-13/bcec739ff4350c4ddf27.json): `7 tool(s) added; 19 field(s) changed; signals: imperative_language_introduced` **(notable)**
- 2026-11-12: [count changed, schema changed, tool added](../../deltas/2026-11-12/bcec739ff4350c4ddf27.json): `10 tool(s) added; 13 field(s) changed`
- 2026-11-07: [count changed, tool added](../../deltas/2026-11-07/bcec739ff4350c4ddf27.json): `3 tool(s) added`
- 2026-11-06: [count changed, description changed, tool added](../../deltas/2026-11-06/bcec739ff4350c4ddf27.json): `3 tool(s) added; 2 field(s) changed; signals: length_more_than_doubled`
- 2026-11-05: [count changed, description changed, schema changed, tool added](../../deltas/2026-11-05/bcec739ff4350c4ddf27.json): `2 tool(s) added; 9 field(s) changed`
- 2026-11-04: [count changed, tool added](../../deltas/2026-11-04/bcec739ff4350c4ddf27.json): `2 tool(s) added`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://mcp.bamf.ai"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
