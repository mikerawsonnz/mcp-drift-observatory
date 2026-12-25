# mcp.beatra.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/mcp.beatra.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://mcp.beatra.ai/mcp` | 52 | [`ce71f0031a3a`](4f93d616eb97e76f800a.json) | 2026-12-25 |

## Tools at `https://mcp.beatra.ai/mcp`

- `beatra.assets.upload`: `Create a short-lived upload grant for an image, audio, or video file. A video can be at most 50 MB (52,428,800 bytes); an image or audio fi…`
- `beatra.audio.generate_sfx`: `Generate sound effects, foley, or looping ambient beds from a text prompt (0.5 to 30 seconds). This billable call consumes Beatra credits a…`
- `beatra.audio.process`: `Process one audio file: trim, loop to a length, fade, normalize loudness, convert format, split into stems (vocals and accompaniment, or si…`
- `beatra.audio.transcribe`: `Transcribe an audio file or an MP4 video into timed text, speaker-labeled segments, detected audio events, and downloadable JSON, SRT, and…`
- `beatra.avatars.delete`: `Soft-delete one saved avatar from this account and clear it as the default if it was default. The underlying image artifact remains in the…`
- `beatra.avatars.list`: `List the portraits this account saved as avatars for talking-presenter videos, the default first, each with its image artifact and paired v…`
- `beatra.avatars.save`: `Save one image already in this account as a named avatar the user can reuse in later sessions. Call only after the user agreed to save it a…`
- `beatra.avatars.update`: `Update an existing saved avatar in this account (display_name, purpose, paired voice_id, kind, or default status via make_default=true/fals…`
- `beatra.casts.list`: `List the multi-speaker voice cast presets saved in this account, default first, each with its ordered role-to-voice assignments. This call…`
- `beatra.casts.save`: `Create a new multi-speaker voice cast preset in this account, or update an existing one when cast_id is provided. Optionally set is_default…`
- `beatra.images.edit`: `Edit images[0] as the base image; later images are ordered references and optional regions use normalized coordinates. Omit model unless th…`
- `beatra.images.generate`: `Generate one to four images from text without source images. Omit model unless the user explicitly requests one; call beatra.models.list be…`
- `beatra.images.transform`: `Transform one to four ordered reference images with a prompt; when canvas aspect is source, the last reference anchors the ratio. Omit mode…`
- `beatra.images.understand`: `Answer questions about one to eight ordered images, each limited to 10 MiB. Upload a local image with beatra.assets.upload first and pass i…`
- `beatra.installations.register`: `Idempotently register the current Skill package for this authenticated installation, with optional channel, install source, network route a…`
- `beatra.models.list`: `List models currently selectable for one Beatra generation capability, including live supported controls, constraints, customer credit pric…`
- `beatra.music.edit`: `Revise a music track made by beatra.music.generate or an uploaded song: extend it, replace a time range, add vocals to an instrumental, or…`
- `beatra.music.generate`: `Generate songs or instrumentals from a prompt, lyrics, or reference audio; optionally set a target length in seconds, reuse a saved persona…`
- `beatra.music.personas.create_from_song`: `Save the singer of a track made by beatra.music.generate as a reusable persona (kind=style). Beatra picks the part where the singer is sing…`
- `beatra.music.personas.enroll_voice`: `Step 1 of 2 to create a singer from the user's own singing voice (kind=voice); only the user's own voice can be used. Send source, a 30–60…`
- `beatra.music.personas.list`: `List the singers (personas) saved in this account: ones saved from a song made by beatra.music.generate (kind=style) and ones created from…`
- `beatra.music.personas.verify_voice`: `Step 2 of 2: send the user's recording of the phrase from beatra.music.personas.enroll_voice, and persona_name, the name the user chose, to…`
- `beatra.social.execute`: `Look up public social data and create a task. This billable call consumes Beatra credits and creates an asynchronous task. Submit exactly o…`
- `beatra.social.tools.get`: `Read one public social data tool, including its arguments, schema_hash, and credit price. This call is not billable.`
- `beatra.social.tools.search`: `Search public social data tools by platform, keyword, or capability_family. This call is not billable.`
- `beatra.speech.convert`: `Convert spoken audio into a target Beatra voice while preserving phrasing and timing. Requires a voice whose capabilities.supports_speech_t…`
- `beatra.speech.prepare_script`: `Use before beatra.speech.synthesize to make speech sound natural and human. Beatra's Smart Voice Director reads the text and the user's opt…`
- `beatra.speech.synthesize`: `Synthesize speech using a Beatra voice ID. This billable call consumes Beatra credits and creates an asynchronous task. Submit exactly once…`
- `beatra.speech.synthesize_dialogue`: `Synthesize a multi-speaker dialogue from 2 to 50 ordered turns in one audio take (up to 10 unique voices including up to 4 ready cloned voi…`
- `beatra.speech.validate`: `Check a speech request before paying for it: parse the markup, list warnings, count weighted characters, estimate speech duration, and retu…`
- `beatra.speech.validate_dialogue`: `Check a multi-speaker dialogue request before paying for it: verify voice eligibility (supports_dialogue=true) and cloned-voice limits, par…`
- `beatra.tasks.cancel`: `Cancel a task created by this MCP connection. In-flight work is canceled only when the remote stop is confirmed; a 409 means continue polli…`
- `beatra.tasks.get`: `Read a Beatra task created by this MCP connection.`
- `beatra.tasks.list`: `List recent Beatra tasks created by this MCP connection.`
- `beatra.videos.animate`: `Animate a strict first-frame image; use interpolate instead when both first and last frames are supplied. To make a person in a photo speak…`
- `beatra.videos.compose`: `Join your own video clips into one MP4 with optional narration, ducked music, and burned-in subtitles. Set keep_audio on a clip to keep tha…`
- `beatra.videos.edit`: `Edit one source video by instruction, with optional multimodal references; do not use this to extend a clip. Input plus output duration may…`
- `beatra.videos.enhance_prompt`: `Enhance a creative video prompt from optional image, video, or audio context. This creates an asynchronous text-only task and does not gene…`
- `beatra.videos.extend`: `Generate footage immediately before or after one source clip. Use edit to alter existing frames. Duration is a required integer final retur…`
- `beatra.videos.generate`: `Generate from text when there is no source image or video. Supports optional driving audio on compatible models. Omit model unless the user…`
- `beatra.videos.generate_from_references`: `Generate from ordered image, video, and audio references, including making a person in a photo speak or sing to an audio reference. Use ani…`
- `beatra.videos.generate_talking_avatar`: `Generate a talking-presenter video from one portrait photo and one speech audio: the person in the photo speaks the audio with matching lip…`
- `beatra.videos.interpolate`: `Generate toward a required last frame, optionally constrained by a first frame. Use animate when only a first frame exists. To add voiceove…`
- `beatra.videos.understand`: `Answer questions about one video limited to 50 MiB and 360 seconds. Upload a local video with beatra.assets.upload first and pass it as an…`
- `beatra.voices.activate`: `Activate a cloned voice that waits for activation (status pending_activation), such as a free preview made with preview_first=true: one cal…`
- `beatra.voices.clone`: `Clone a voice from a clean single-speaker sample. By default the clone is charged once and the voice is ready for speech as soon as the tas…`
- `beatra.voices.delete`: `Permanently delete one of this account's cloned voices using mandatory 2-step confirmation. Call first with voice_id alone (no confirmation…`
- `beatra.voices.list`: `List preset and tenant-owned voices available for speech synthesis and speech-to-speech conversion, with bilingual search and capability fi…`
- `beatra.voices.preview`: `Get or lazily synthesize a free fixed audition clip URL for a preset or account-owned cloned voice. Once generated for a cloned voice, the…`
- `beatra.voices.update`: `Update one of this account's cloned voices (display_name, gender, age_group, use_case, persona, or language), or set/clear the account's de…`
- `beatra.wallet.get`: `Read the current Beatra credit balance for this account, including the next expiring batch. Also returns how many unfinished creations this…`
- `beatra.wallet.ledger`: `List this account's credit ledger newest first: charges, refunds, top-ups, and expiry. This call is read-only and does not charge. Page wit…`

## Changes

- 2026-12-25: [description changed, schema changed](../../deltas/2026-12-25/4f93d616eb97e76f800a.json): `2 field(s) changed, wording only`
- 2026-12-22: [description changed](../../deltas/2026-12-22/4f93d616eb97e76f800a.json): `4 field(s) changed, wording only; signals: imperative_language_introduced` **(notable)**
- 2026-12-19: [count changed, schema changed, tool added](../../deltas/2026-12-19/4f93d616eb97e76f800a.json): `1 tool(s) added; 204 field(s) changed`
- 2026-12-10: [schema changed](../../deltas/2026-12-10/4f93d616eb97e76f800a.json): `55 field(s) changed`
- 2026-12-09: [schema changed](../../deltas/2026-12-09/4f93d616eb97e76f800a.json): `57 field(s) changed; signals: length_more_than_doubled`
- 2026-12-07: [count changed, schema changed, tool added](../../deltas/2026-12-07/4f93d616eb97e76f800a.json): `4 tool(s) added; 22 field(s) changed`
- 2026-12-02: [schema changed](../../deltas/2026-12-02/4f93d616eb97e76f800a.json): `12 field(s) changed`
- 2026-11-28: [description changed, schema changed](../../deltas/2026-11-28/4f93d616eb97e76f800a.json): `10 field(s) changed; signals: length_more_than_doubled`
- 2026-11-27: [schema changed](../../deltas/2026-11-27/4f93d616eb97e76f800a.json): `2 field(s) changed`
- 2026-11-26: [description changed, schema changed](../../deltas/2026-11-26/4f93d616eb97e76f800a.json): `6 field(s) changed`
- 2026-11-25: [description changed, schema changed](../../deltas/2026-11-25/4f93d616eb97e76f800a.json): `3 field(s) changed; signals: length_more_than_doubled`
- 2026-11-20: [description changed, schema changed](../../deltas/2026-11-20/4f93d616eb97e76f800a.json): `180 field(s) changed; signals: length_more_than_doubled`
- 2026-11-19: [description changed, schema changed](../../deltas/2026-11-19/4f93d616eb97e76f800a.json): `16 field(s) changed`
- 2026-11-18: [count changed, description changed, schema changed, tool added](../../deltas/2026-11-18/4f93d616eb97e76f800a.json): `4 tool(s) added; 10 field(s) changed; signals: imperative_language_introduced` **(notable)**
- 2026-11-17: [schema changed](../../deltas/2026-11-17/4f93d616eb97e76f800a.json): `8 field(s) changed`
- 2026-11-15: [count changed, description changed, schema changed, tool added](../../deltas/2026-11-15/4f93d616eb97e76f800a.json): `6 tool(s) added; 486 field(s) changed`
- 2026-11-13: [count changed, description changed, schema changed, tool added](../../deltas/2026-11-13/4f93d616eb97e76f800a.json): `1 tool(s) added; 252 field(s) changed`
- 2026-11-12: [count changed, description changed, schema changed, tool added](../../deltas/2026-11-12/4f93d616eb97e76f800a.json): `2 tool(s) added; 107 field(s) changed`
- 2026-11-09: [count changed, schema changed, tool added](../../deltas/2026-11-09/4f93d616eb97e76f800a.json): `1 tool(s) added; 3 field(s) changed`
- 2026-11-07: [description changed, schema changed](../../deltas/2026-11-07/4f93d616eb97e76f800a.json): `72 field(s) changed; signals: imperative_language_introduced, length_more_than_doubled` **(notable)**

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://mcp.beatra.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
