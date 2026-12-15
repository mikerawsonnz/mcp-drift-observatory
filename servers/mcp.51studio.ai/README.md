# mcp.51studio.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/mcp.51studio.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://mcp.51studio.ai` | 53 | [`f8c408066828`](0b02dfa5819b8afff29b.json) | 2026-12-15 |

## Tools at `https://mcp.51studio.ai`

- `51studio_ai_cast_characters`: `AI-cast 2–5 characters from the project's story settings and save them into its character library (async). Reserves 4 credits, settled on a…`
- `51studio_append_long_film`: `Long films: add blocks at the end (async). after = the segment count the film has now (asking again adds nothing twice).`
- `51studio_batch_generate_scenes`: `Batch-generate scene images for a project (async).`
- `51studio_cancel_job`: `Cancel a pending/running job.`
- `51studio_change_long_film_block`: `Long films: change one block (verb edit, with index) or put a new block in (verb insert, with at and after); edit-quote / insert-quote give…`
- `51studio_create_character`: `Create a character. An image_url photo is stored and registered for video (image_mode:"redraw" makes an AI character sheet instead); poll p…`
- `51studio_create_episode`: `Create an episode under a project.`
- `51studio_create_library_character`: `Create a character in the workspace's library (no project): name, description / appearance, image_url (a photo, registered for video; image…`
- `51studio_create_long_film`: `Long films: make one (async, 202). id = your own UUID (asking again with it answers the same film). given = { woman, man?, second?, room?,…`
- `51studio_create_project`: `Create a project. format = drama/ad/film.`
- `51studio_create_same_style_video`: `Same-style clips: make one (async, 202). id = your own UUID (asking again with it answers the same clip). photos = one picture URL per pers…`
- `51studio_create_scene`: `Create a scene row.`
- `51studio_create_storyboard`: `Create one shot directly (no script): a prompt plus optional characters and scene. Render it with generate_video.`
- `51studio_credits`: `Workspace balance + per-key monthly quota.`
- `51studio_delete_character`: `Delete a character.`
- `51studio_delete_project`: `Delete a project (cascades).`
- `51studio_delete_scene`: `Delete a scene.`
- `51studio_generate_character_images`: `Make 1–4 images of a character that keep its likeness (async; returns job_id). The character's own image is the reference and is not change…`
- `51studio_generate_character_video`: `Make a video of a character that keeps its likeness (async; returns job_id and the model, resolution, aspect ratio and duration it uses). Q…`
- `51studio_generate_storyboards`: `Trigger storyboard generation (async). Returns job_id.`
- `51studio_generate_video`: `Trigger SeeDance video for one storyboard. Returns job_id. first_frame_image_url starts the clip on that image (last_frame_image_url ends i…`
- `51studio_get_job`: `Poll an async job by id.`
- `51studio_get_long_film`: `Long films: progress of a film; its URL once every segment is made and joined.`
- `51studio_get_same_style_video`: `Same-style clips: progress, and the clip's url once it is made.`
- `51studio_get_storyboard`: `Get a single shot.`
- `51studio_list_character_media`: `List the images and videos made of a character, newest first (kind: image/video). Paged: pass next_cursor back as cursor.`
- `51studio_list_characters`: `List a project's characters.`
- `51studio_list_jobs`: `List recent jobs (debugging). Filter by status/type.`
- `51studio_list_library_characters`: `List the workspace's character library (characters in no project), newest first; with external_user_id, one partner user's characters. Page…`
- `51studio_list_long_film_examples`: `Long films: example clips of each block, to show what a block looks like.`
- `51studio_list_projects`: `List all projects in the workspace.`
- `51studio_list_same_style_samples`: `Same-style clips (if enabled for your workspace): the samples you can remake with your own people — id, title, seconds, ratio, resolutions,…`
- `51studio_list_scenes`: `List a project's scenes.`
- `51studio_list_storyboards`: `List storyboards for an episode.`
- `51studio_long_film_options`: `Long films (if enabled for your workspace): what a choice can hold — looks, block kinds and their seconds — and a library of ready-made AI…`
- `51studio_produce_episode`: `Run the full pipeline for an episode (script→characters→scenes→storyboards→videos). Returns job_id.`
- `51studio_quote_long_film`: `Long films: the price of a choice before making it (credits; nothing is held). choice = { version: 3, look, blocks } as long_film_options d…`
- `51studio_quote_long_film_append`: `Long films: the price of adding blocks at the end of a film.`
- `51studio_quote_long_film_redo`: `Long films: what making each segment again costs now.`
- `51studio_quote_same_style`: `Same-style clips: the price of one sample in credits (nothing is held). resolution defaults to the sample's own.`
- `51studio_redo_long_film_segment`: `Long films: make one segment again (index from get_long_film).`
- `51studio_regenerate_character_image`: `Regenerate a character portrait (async). Optional: aspectRatio, imageProvider; referenceImageUrls (up to 3 photos of the character, e.g. a…`
- `51studio_regenerate_scene_image`: `Regenerate a scene image (async).`
- `51studio_regenerate_storyboard_image`: `Regenerate one shot's image (async).`
- `51studio_retry_job`: `Re-dispatch a failed job. Returns NEW job_id.`
- `51studio_stitch_long_film`: `Long films: join the film again leaving out some segments (skip = [index…]). Nothing is made again or charged.`
- `51studio_update_character`: `Patch a character. A new image_url is prepared like on create; poll preparation.job_id before generating video.`
- `51studio_update_project`: `Patch project fields (name, logline, synopsis, genre, style_config…).`
- `51studio_update_scene`: `Patch a scene.`
- `51studio_update_storyboard`: `Patch a shot (prompt, dialogue, duration, scene_id, character_ids, sequence…).`
- `51studio_upload_script`: `Replace the script for an episode (raw text, '========' as segment delimiter).`
- `51studio_video_status`: `Cheap status check for a storyboard's video (url, cover, status, expiry).`
- `51studio_whoami`: `Show caller identity (workspace, scopes).`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://mcp.51studio.ai"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
