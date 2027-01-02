# mcp.4lines.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/mcp.4lines.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://mcp.4lines.ai/mcp` | 71 | [`dd6b4c3f498a`](b866b2c8a6a813d6c9be.json) | 2027-01-02 |

## Tools at `https://mcp.4lines.ai/mcp`

- `add_annotations`: `Writes a text, a note, a label or a callout on the plan, with or without an arrow. Writes on the plan like CAD (texto, nota, leyenda, llama…`
- `add_dimensions`: `Dimensions the plan like a CAD dimension command (cota, acotar, croquis acotado): a wall length on one face ({wall_id, face}), an opening w…`
- `add_dividers`: `Draws OPEN-SPACE DIVIDERS (separador entre estancias abiertas): the zero-thickness line between two rooms that share one space with no wall…`
- `add_furniture`: `Places furniture from the catalogue (mobiliario, armario empotrado, pilar). Footprint defaults to architectural standards per kind (bed_dou…`
- `add_lines`: `Draws CAD lines on the plan (lineas de dibujo): line, polyline (open or closed), rectangle, circle and arc, thin, medium or dashed, in plan…`
- `add_openings`: `Puts doors and windows in a wall or a facade. Adds doors and windows to existing walls (puertas, ventanas, balconeras). Each opening anchor…`
- `add_project_level`: `Add a new floor (level) to an authorized account project, so you can draw on it. Requires model-edit permission. position "above" (default)…`
- `add_slab_opening`: `Cuts an opening in the floor slab of the level (hueco de forjado): a service shaft or riser (patinillo, hueco de instalaciones), a stair op…`
- `add_walls`: `Draws walls: exterior walls and partitions. Adds walls to a plan, also the survey of what exists today (levantamiento, estado actual) with…`
- `add_zone_lines`: `Draws ZONE BOUNDARY LINES of an area scheme (dwellings, use, common areas — what Revit calls areas). A zone line is a zero-thickness bounda…`
- `apply_drawing_operations`: `Draws on the sheets and CAD views of an authorized project in one atomic batch: electrical plan, outlets, sockets, switches (dibujar, rotul…`
- `apply_plan_json`: `BULK composition valve: replaces the whole plan with a complete document in one atomic call (all-or-nothing validation). Best for CREATING…`
- `apply_project_operations`: `Edit the saved account project: one atomic batch of the modelling tools of this server; a failed operation cancels the whole batch. Require…`
- `apply_variant`: `Keeps one option of solve_program: the one the user chooses. Materializes one variant from a previous solve_program call into the plan: REP…`
- `create_plan`: `Creates a new empty single-storey floor-plan draft and returns plan_id, plan_token, claim_url and expires_at. Unclaimed drafts live seven d…`
- `delete_annotation`: `Removes dimensions, lines, texts, leaders and tags by id (borrar cotas o textos). A span of a running dimension takes its whole chain, as i…`
- `delete_camera`: `Removes a camera by id, or several with camera_ids, and frees their slots. Warns if none is left. Example: {"plan_token":"4lp_...","camera_…`
- `delete_divider`: `Removes an open-space divider (separador), or several with divider_ids. The two areas it split become one; if both had a room label, only o…`
- `delete_furniture`: `Deletes furniture from the plan: a sofa, a bed, a table, a chair, an armchair or any other piece. Removes a furniture piece by id, or sever…`
- `delete_opening`: `Removes a door or window by id — or several with opening_ids — leaving its wall intact. This is how you take an opening out — never delete…`
- `delete_room`: `Removes a room LABEL, or several with room_ids. The space its walls enclose stays exactly as it is — what goes away is the name, and with i…`
- `delete_slab_opening`: `Closes an opening of the floor slab (patinillo, stair opening, double height): the slab gets its area back. Name it by slab_opening_id (the…`
- `delete_wall`: `Deletes a wall AND its anchored openings (explicit cascade: the response lists removed_openings). Pass wall_ids to delete several in one ca…`
- `delete_zone`: `Removes a zone anchor (name, use), or several with zone_ids. The region its lines enclose stays, unnamed; remove the lines too if the zone…`
- `describe_plan`: `Reads the plan room by room, measured by the server: the size of each room, its doors and windows, the way in from the entrance, and the fr…`
- `design_bathroom`: `Designs a LINEAR BATHROOM and places it in one call. You name the room; the server measures it and attempts the row. Use it for enclosed ba…`
- `design_bedroom`: `Designs a BEDROOM and places it in one call. You name the room; the server measures it, picks the headboard wall and lays out the bed, the…`
- `design_kitchen`: `Designs a FITTED KITCHEN and places it in one call. Use it for any kitchen instead of stacking pieces with add_furniture. THE SHAPE IS THE…`
- `design_living`: `Designs a LIVING ROOM (or a living-dining, or the whole LDK) and places it in one call. You name the room; the server measures it, splits t…`
- `duplicate_plan`: `Makes an independent copy of a draft, with its own plan_token and claim_url, so you can work on the copy and leave the original as it is. U…`
- `duplicate_project`: `Make a copy of an authorized account project in the same account, to work on the copy and leave the original untouched. Use it when the use…`
- `edit_project_image`: `Changes something in a render: the floor, a wall color, a material, the lighting, a piece of furniture. Retouch one image of an authorized…`
- `export_drawings`: `Makes files of the sheets of an authorized project, to deliver or print (entregar, imprimir, exportar, PDF, DXF). "pdf": one file with a pa…`
- `get_capabilities`: `Returns what this 4lines.ai MCP server can do for you right now: contract version, available tools, limits, and how to start. On demand, us…`
- `get_drawings`: `Reads the presentation side of an authorized project (láminas, cajetín, vistas CAD, capas, carpinterías) and the revision a change needs. W…`
- `get_plan`: `Returns the full plan document (public schema, meters) plus a summary. Use it to reason over current state; prefer granular tools for edits…`
- `get_plan_scene`: `Data source for the interactive plan viewer (the UI that view_plan renders): the plan as an SVG drawing plus per-room floor areas and eleme…`
- `get_project`: `Read an authorized project revision, updated_at, editor_active, and real floor IDs, and zoom into a room or an area of its image (acercar:…`
- `get_project_scene`: `Widget-only live scene for one real project floor. Requires host OAuth and a matching view session; the session alone grants no access. sin…`
- `get_render_job`: `Checks whether a render is finished: the image is ready, still being generated, or failed. Read an image started with render_project_camera…`
- `get_render_options`: `Read what renders of the connected 4Lines account can use right now, without spending anything: the render credits left (this cycle and ext…`
- `hang_doors`: `Hangs the hinged doors of the plan the way an architect would, from the rooms it already has: the leaf swings INTO the room the door serves…`
- `image_card_data`: `Widget-only data of the image card: an image or a camera photo already taken, the zone the user painted, a new camera photo and the chosen…`
- `list_project_images`: `List the images of an authorized project, newest first, with small thumbnails you can see: its renders, its edited versions (also those mad…`
- `list_projects`: `List saved account projects with folder-cover metadata (id, title, created_at, updated_at, access: "none"/"read"/"write", access_url). Conn…`
- `measure`: `Measures on the server: how far apart two things are, the space between them or around a piece or a door, how long a walking route (recorri…`
- `move_camera`: `Moves, turns or re-aims an existing camera to point at a different view or angle. Re-aims an EXISTING camera: position, direction, field of…`
- `move_furniture`: `Moves and/or rotates a furniture piece by id, and controls wall anchoring. An anchored piece keeps its anchor until freed with free_standin…`
- `move_project_furniture`: `Move one existing, unlocked, unanchored furniture piece on an explicitly identified floor of an authorized account project. Read get_projec…`
- `open_image_card`: `Open a card in the conversation with the images of an authorized project, for the user to see or to work on by hand. mode "show": the user…`
- `place_camera`: `Puts a camera in a room, or in front of a facade, and aims it at the view you want. Places a camera on the plan: a point of view, saved wit…`
- `preview_image_zone`: `Mark a zone of one image of an authorized project and see it tinted over the picture, free, before any retouch. Give exactly one of: box or…`
- `preview_project_camera`: `Take the 3D photo of a camera on an authorized project: the view of the 4Lines camera panel, from the saved plan, as an image you can look…`
- `query_plan`: `Says what is at a point, in a room or in an area of the plan. Stateless "selection": returns compact addressable listings (ids + geometry)…`
- `render_project_camera`: `Make a photorealistic image of an authorized account project from a camera photo. It spends render credits of the user's 4Lines account: 1…`
- `renew_project_view`: `Renew this widget session using current host OAuth and its original active grant. Never upgrades permission or changes project. The session…`
- `request_project_access`: `Create a short-lived account-bound link to the 4lines project consent screen. The owner chooses the project and read or edit permission in…`
- `resolve_claimed_project`: `Resolve the original draft plan_id to its saved account project after claim. Requires the owner OAuth and explicit project permission. draf…`
- `set_room`: `Labels rooms. Pass "rooms" to label or rename a WHOLE FLOOR in one call — ten rooms, one call — or the single-room fields to create or repl…`
- `set_zone`: `Names a ZONE of an area scheme: an anchor point inside the region the zone lines enclose, plus name, use (dwelling / commercial / common /…`
- and 11 more in [b866b2c8a6a813d6c9be.json](b866b2c8a6a813d6c9be.json)

## Changes

- 2027-01-02: [count changed, instructions changed, tool removed](../../deltas/2027-01-02/b866b2c8a6a813d6c9be.json): `1 tool(s) removed; server instructions changed`
- 2027-01-01: [description changed](../../deltas/2027-01-01/b866b2c8a6a813d6c9be.json): `16 field(s) changed, wording only`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://mcp.4lines.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
