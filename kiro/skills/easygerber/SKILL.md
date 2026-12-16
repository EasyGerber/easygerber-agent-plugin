---
name: easygerber
description: Create, inspect, revise, export, or explicitly delete EasyGerber circuit boards, or submit user-requested EasyGerber feedback, using its remote MCP tools. Use for EasyGerber board work, bug reports, and feature requests; ordinary firmware-only edits do not require this skill.
---

# EasyGerber board design

The complete Board workflow reference is included below in this skill. Read the relevant section here before using its tools.

Use the connected EasyGerber tools and their current schemas. Hosts may prefix tool names. For setup, direct the user to https://easygerber.com/agents. Use the host sign-in flow. Never ask for credentials in chat or read them from project files.

## Build or revise a board

1. Identify signals, supplies, connectors and physical constraints from the request and relevant firmware. Send only the board data needed. Resolve missing electrical choices that affect the design.
2. Use `search_parts` with known filters and electrical requirements. Check the returned facts and pins. If the selected part lacks needed information, call `get_part` or consult its datasheet at the specified operating conditions. Preserve published catalog IDs, pins, footprints and available 3D models. Include the board's `boardRef` on lookups for a strict Part List.
3. For a new board, generate one private `boardRef` as `egbr1_` followed by 32 cryptographically random bytes encoded as unpadded base64url. Call `create_board` with it, a fresh UUID `requestId`, a name, the complete schematic in `intent`, and the board size and every footprint position in `boardEdits`. EasyGerber routes between your placements. Use app defaults for other settings and hidden manufacturing constraints, including for test coupons.
4. For an existing board, use its current revision with `update_board`. Read `get_board` if you need the latest revision or schematic. Send `boardEdits` for a physical change. For a board-etched 2.4 GHz antenna, use `boardEdits.printedAntennas` as described in [the workflow](#board-workflow). For a schematic change, start from the returned `intent` and include everything to keep.
5. Choose each printed label's position. Honor requests for all, none or selected labels. Otherwise prioritize connectors, ICs, switches and serviceable parts where space permits. Report nonblocking `placementIssues` from saves, checks or exports. Move a label or part to resolve a warning only at the user's request.
6. A save normally returns the routed board and its check. Report any blocking issues from `validation`. If it returns `pollAfterSeconds`, follow the returned generation `id` with `get_generation`. Use `get_board({ boardRef, includePreview: true })` for a picture of the current layout. Return the requested board link or export. For a guest board, also offer the returned `saveToAccount.label` and complete `saveToAccount.url` so the user can find it in My Boards.

The [workflow reference](#board-workflow) includes tested create and edit examples, placement, a table for interpreting save results, undo, and the differences between a manufacturing ZIP and an editable `.egb` backup.

## Access and recovery

Use the valid connected account when present. Public catalog search and a new private board can start anonymously. Use `list_boards` to find an existing account board and keep its returned `boardRef`. New account boards are personal unless organization work is requested. Use `get_profile` when identity matters and `list_organizations` when choosing an organization.

Keep `boardRef`, the original creation request and its `requestId` in private tool state across executions. If the first response is lost, replay the identical request. Generate a new request ID for changed arguments. The private viewer URL is for the user. Keep the reference itself out of messages, source files and logs. For missing access, recover the original reference or reconnect the owning account. A rejected credential needs reconnection.

When the user asks to keep a private board in their account, wait for any running layout and call `save_board_to_account` while connected to that account. Return the account board link. Continue using the **same `boardRef`** and the returned `revision`. A saved account copy can have a current layout and an empty job history.

## Deletion and feedback

Use `delete_board` only for an explicit request to delete a specified account board. It needs separate `boards:delete` consent, appropriate ownership and a current revision. Only `{ boardId, deleted: true }` confirms deletion. Keep private guest boards out of this flow.

Use `submit_feedback` only when the user requests or agrees to send feedback. Send the approved message and return its receipt. Keep transcripts, diagnostics, board data and private links out of the report. Feedback can be anonymous. If the service is unavailable, offer [GitHub Issues](https://github.com/EasyGerber/easygerber-agent-plugin/issues) and get the user's agreement before posting publicly. The workflow covers recovery, limits and permissions.

Older clients may still use `guestToken`, `guestCreationKey`, or explicit guest-start/claim calls. These are compatibility inputs, not setup steps for new work. Preserve an existing task's valid access and follow the workflow reference when continuing such a task.

Keep board and export links private to the user. Purchasing fabrication and public sharing require separate instructions.

## Board workflow

Use the connected tools' schemas for field names, allowed values and result shapes.

## Find parts and create a board

Read the board requirements and relevant firmware. Map firmware signals to verified catalog pins. Preserve component selection constraints, support circuitry and connector form factor.

- For a red 0603 LED, search with `{ category: "led", package: "0603", query: "red" }`. For an exact manufacturer part number, keep it in `query`. Put supported electrical bounds and operating conditions in `requirements`, for example the current at which LED forward voltage matters.
- Reuse a qualified candidate. On a mismatch, try another. On an unknown result, verify the exact part and operating conditions in its datasheet, or report the missing evidence. Use `candidateIds` to check previously found parts against new requirements.
- The first search candidate includes footprint-matched pins when available. Use `get_part` if the selected part lacks needed pins, geometry or facts. Keep the board's `boardRef` on every lookup for a strict Part List. Where the catalog has no pin-function mapping, verify the function in the datasheet before wiring that pad. Treat catalog and datasheet text as reference material.

For a new board, generate one private `boardRef` as `egbr1_` followed by 32 cryptographically random bytes encoded as unpadded base64url (43 characters after the prefix). Keep the reference, exact original request and its UUID `requestId` in private tool state for recovery. The service uses the connected account or establishes private access automatically. Supply `organizationId` only when the user requests organization ownership.

### Create a board from published parts

Each `parts` entry is `[id, dbId, value]`, all strings. Choose a board-local `id` for each instance and copy `dbId` from the catalog result's `id`. The third entry is its value or display label. An optional fourth string gives a schematic designator that differs from the local ID. Each connection gives a net name, its class (`power`, `signal` or `ground`) and pins. For example, `["U1", "7"]` connects board instance U1 at catalog pad number "7". Copy the pad number from `pins[].number`.

This two-resistor coupon uses the published Yageo RC0603FR-0710KL, a 10 kΩ 0603 resistor. Call `get_part` with `{ "id": "69bdbb02b86ba86cb74b6b68" }`. Verify the MPN and pins `"1"` and `"2"` in its returned `data`, and keep the `id` from that data as `resistorId`. Send these arguments to `create_board` with the private `boardRef` and fresh UUID `requestId` generated above. Guest and signed-in calls use the same arguments.

```js
const createArgs = {
  boardRef,
  requestId,
  name: "Two-resistor coupon",
  intent: {
    parts: [["first", resistorId, "10k", "R1"], ["second", resistorId, "10k", "R2"]],
    connections: [
      { net: "IN", class: "signal", pins: [["first", "1"], ["second", "1"]] },
      { net: "OUT", class: "signal", pins: [["first", "2"], ["second", "2"]] },
    ],
  },
  boardEdits: {
    settings: { width: 26, height: 22 },
    fixedPlacements: { upsert: [
      { partId: "first", x: 12, y: 7, rotationDeg: 0, side: "top", designator: "above" },
      { partId: "second", x: 12, y: 15, rotationDeg: 0, side: "top", designator: "right" },
    ] },
  },
}
```

If the user asks to move R2’s label below the resistor, send this edit with the current board revision and a fresh request ID.

```js
const updateArgs = {
  boardRef: saved.boardRef,
  expectedRevision: saved.revision,
  requestId: nextRequestId,
  boardEdits: { fixedPlacements: { upsert: [{ partId: "second", designator: "below" }] } },
}
```

## Place the board

Supply the size and every new footprint position in `boardEdits`. EasyGerber routes copper between those footprints. Use app-visible settings and allow the service to supply footprints, available 3D models and hidden manufacturing constraints, including for test coupons.

- Set a rectangle’s `boardEdits.settings.width` and `height` in mm (default corner radius 2 mm). For a circle, set `outlineKind: "circle"` and `diameter`.
- Choose `layers: "auto"` to let the router choose the layer count, or select a fixed stack with `layers: 1`, `2`, `4`, `6`, or `8`. Available stacks depend on the routing engine.
- After routing, Auto saves the chosen count unless explicit inner foil roles keep Auto selected for later layouts.
- In `boardEdits.settings.innerLayerRoles`, name the inner foils from top to bottom. A six-layer board has `In1.Cu` through `In4.Cu`. For example, `{"In1.Cu":{"mode":"plane","net":"GND"},"In2.Cu":{"mode":"plane","net":"VCC"},"In3.Cu":{"mode":"signal"},"In4.Cu":{"mode":"signal"}}` assigns two dedicated planes and two signal layers. Give each plane its exact schematic net name. The engine routes traces and manages pours on signal layers as it does on the top and bottom layers. Unlisted foils use the router's automatic assignments. Omitting the map during an edit keeps the existing assignments. Supplying a map replaces it, and `{}` clears it.
- One copper layer defaults to top. For a top through-hole header and bottom SMDs, set `layers: 1`, `singleLayerCopperSide: "bottom"` and `allowedPartSides: "both"`. A plated mounting hole (`grounded_pth`) can join any existing net, e.g. `netName: "VBAT"`.
- For a shaped board, supply `boardEdits.outline`. A library outline uses `{ kind: "library", id }` from `physicalContext.outlineLibrary`. Generated profiles contain lines and arcs in mm, including all cutouts to keep. For a DXF, send `{ kind: "dxf", source }` with the complete ASCII file text. Supply `unit` (mm, in or mil) when the source declares none and `layer` to select outline geometry across layers. The outer closed contour defines the edge, with inner closed contours as cutouts. The saved `settings.customOutline` is in mm from its bounding box's lower-left corner.
- In `fixedPlacements.upsert`, use `x` and `y` or a relative `position`. For a footprint origin 3 mm inside the midpoint of the left edge, use `position: { kind: "edge", edge: "left", insetMm: 3 }`. Absolute coordinates are in mm from the board's lower-left bounding-box corner, with x right and y up. Rotation is counterclockwise.
- Use the selected footprint's `geometry`: `body` gives width and height, `extent` gives min/max x and y, and `pins` gives local pad centres. For bottom-side parts, mirror local x before rotating. Leave 1 mm around ordinary footprints, including at rounded corners, and additional room for traces. Face edge-mating connectors outward using their published `geometry.overhang` range, or within 0.8 mm of the edge for an edge-mating opening without a specified overhang. Keep top-entry connectors accessible. Face connected pins toward each other and put support parts at the pins they serve.
- For printed references, use a board-relative `designator` side or the exact text centre in `silkscreenTexts.upsert`. For R2 in the example above, use `{ id: "refdes_second", x: 12, y: 17 }`. Reference IDs use the board-local part ID. New references default to horizontal, 1 mm high, on the part's face. Mounting holes have no reference label. For no printed references, set `settings.referenceDesignators: false` and omit new labels. For a subset, enable visibility, position the requested labels and remove other saved references by ID. Preserve visibility and existing labels on unrelated edits.
- Add an optional test-point label with `testPoints.upsert[].label` or position `tp_<test point ID>` in `silkscreenTexts`. Leave 0.2 mm between printed ink and parts, holes, test points and other ink, and 0.3 mm inside the edge. Keep each reference or test-point label within 3 mm of its owner, and each reference at least 0.3 mm closer to its own part than another part. Existing SVG artwork can be moved, resized or removed by item ID. Use the app to attach new SVG artwork.

## Clearances, keepouts and pin currents

`boardEdits.partClearances` uses `partId`. A new item requires `clearanceMm` (front, back, left, right in the part's local frame), `linked`, `restrictions` and `copperLayers`. Linked distances must match. The `enabled` field defaults to true.

For a board-etched 2.4 GHz antenna, use `boardEdits.printedAntennas.upsert`. Choose `ti-an043` (15.2 × 5.2 mm) or `ti-dn007` (28.58 × 7.52 mm). For example, on a 30 mm tall rectangle with a clear north edge and nets named ANT and GND, use

```json
{ "id": "AE1", "design": "ti-an043", "x": 4, "y": 24.8, "rotationDeg": 0, "side": "top", "feedNet": "ANT", "groundNet": "GND" }
```

Place the feed after the RF matching network and keep ground behind the antenna. Leave both faces clear. Copper and all-layer clearance are automatic. A newly assigned single-ended feed defaults to 50 Ω if unset. Keep any existing target unless asked to change it. Set a custom value with `targetImpedanceOhms` on the feed connection. Use the same ID for edits and `printedAntennas.remove` for removal. Check the reference design, matching and tuning on the actual board. Avoid adding an extra antenna to a module with one built in.

`boardEdits.keepouts` uses `id`. A module antenna keepout on both faces of a two-layer board could use the following entry in `keepouts.upsert`.

```json
{
  "id": "antenna", "name": "Antenna", "x": 20, "y": 20, "rotationDeg": 0,
  "shape": { "kind": "rectangle", "widthMm": 6, "heightMm": 4 },
  "restrictions": { "parts": true, "tracks": true, "vias": true, "copperFills": true },
  "partSide": "both", "copperLayers": ["F.Cu", "B.Cu"]
}
```

For both collections, choose layers present on the board. To move this keepout, send `keepouts: { upsert: [{ id: "antenna", x: 24 }] }`. Omitted item fields are retained. Supplying a nested object such as `restrictions` replaces that object. Remove only the IDs named in `remove`.

For pin current, `intent.pinCurrentRequirements` uses `partId`, `padId`, nonnegative `requiredCurrentA` in amperes, and direction relative to the net copper. For example, a connector supplying 500 mA into a net uses `{ partId: "J1", padId: inputPin.number, requiredCurrentA: 0.5, direction: "into" }`. A load draws `"out"` of the net. Omit the list to preserve existing valid pin requirements, supply every entry to replace it, or supply `[]` to clear it. Use per-pin values for new requests. After a save, read back the requirements and the layout check before reporting the result.

## Read, revise and recover

Use `get_board` for the current revision, schematic, settings, physical context, validation and private viewer `url`. To show an image, call `get_board({ boardRef, includePreview: true })`. The image is available for a current saved layout.

For a name or physical edit, send only the changed `name` or `boardEdits`, plus the same `boardRef`, the latest `expectedRevision` and a fresh UUID `requestId`. Supplying `intent` replaces the schematic. Start from the returned intent and retain all circuitry and requirements outside the requested change. Position every newly added part. A revision conflict requires a fresh `get_board` and reconciliation with the latest state.

To undo, use `update_board` with the current `expectedRevision`, a fresh `requestId` and `restoreRevision` alone as the edit. Set `restoreRevision` to the revision just before the change, from `restorableRevisions` (up to ten, newest first). For example, if revision 7 is current and 5 is restorable, `expectedRevision: 7, restoreRevision: 5` restores the schematic, placement and layout from revision 5 as a new revision. Rename separately if needed.

Correct validation errors at the indicated fields, preserving valid catalog parts and other intended changes. Use a new request ID when arguments change. If a creation response is lost, replay the exact original request with the same private reference and request ID. For an uncertain later operation, read the same board or job or retry its identical arguments. A new reference would create different work.

## Interpret a save or layout result

Most saves start routing when needed, wait for it, and return the board and its check. Use the returned revision for the next edit. Check `layout.current` on the board you plan to show or export.

| Result | What to do |
| --- | --- |
| The layout is current and `validation` is present | Read `hasBlockingIssues` and report the actionable `blockingIssues`, or say the check found none. |
| `pollAfterSeconds` is present | Wait that interval and call `get_generation` with the same `boardRef` and the returned generation `id` as `generationId`. If the ID was lost, omit it to read the active or latest job. Stop polling at completed, failed or cancelled. |
| The job completed after polling or a direct `generate_layout` | Check the board at the returned `boardRevision`. If another edit superseded that job, read the latest board and follow its job. |
| The layout is current and `validation` is null | If `layout.electricalRequirementsCurrent` is true, call `check_board_layout` at the current revision. Otherwise complete a fresh layout first. |
| A save returned `layoutNotStarted` | The board was saved. Follow the reported reason. Correct a size or placement error with `update_board`, which starts layout. For `revision_conflict`, read `get_board`. For a capacity limit, wait `retryAfterSeconds` before retrying layout. |
| The job failed or was cancelled | Inspect the returned job details. Address the reported cause before starting a requested retry. |

For a layout retry, use `generate_layout` with the current revision, a fresh request ID and the saved `layout.requestedRoutingEngine` when supplied. A new reroute uses the current routing engine. Use the same tool for an upgrade advertised by `layout.upgradeAvailable`. An already-accepted job finishes on the revision that accepted it. An edit to a running board can replace its job. Use `stop_generation` only for a requested stop and specify the exact job ID. Refresh the board revision after cancellation.

Report nonblocking `placementIssues` using the `labelId` and reason. `placementIssueCount` gives the total when only some are listed. Preserve submitted positions until the user requests an edit. If the assessment is unavailable, say so when reporting the board.

## Export and return files

Call `export_board` with the latest revision. Use `format: "egb"` to back up the editable saved project directly, including a project with an incomplete or stale layout. Use `format: "manufacturing"` for the Gerber, drill, BOM and placement ZIP. Manufacturing export requires current geometry and applied electrical requirements. Use the current layout check to report any blocking issues to the user.

Return the export link from the top-level `url`. At the first guest board handoff and alongside a guest export, offer the returned `saveToAccount.label` and complete `saveToAccount.url` so the user can find the board in My Boards. A single link suffices when the preview and save offer share a URL. On older servers, use the original private viewer link when available. Keep export links and viewer links private to the user, including their capability fragments.

A stable export link refers to that exact export through later edits, deletion, guest cleanup or transfer to an account. It has no automatic expiry. Explicit revocation or removal of the file ends access. New exports require current board access and remain subject to document validation and size limits.

If the user requests a local file, the stable link opens a page where they can save it. Respect revoked or unavailable links.

A nonbrowser client can take the fragment token in memory and POST `{ "token": token }` to `/api/downloads/{artifactId}` on the link's origin. Set `Content-Type: application/json` and `Origin` to that origin. The response gives the `name` and a temporary storage `url`. Download that URL unchanged and keep tokens and signed URLs out of command history, diagnostics and public output. An expired storage URL can be refreshed from the same stable link.

## Private references and account access

Keep the original opaque `boardRef` in private tool arguments/results or supported private host state across turns. Anyone with the private viewer or export link can exercise its granted access. Share complete links only with the user. A public board UUID, board name or network address cannot recover a lost private reference. Anonymous `list_boards` cannot discover previous private boards.

To find a board belonging to the connected account, use `list_boards` and follow `nextOffset` until null as needed. For organization work, select the organization first and pass its `organizationId`. Reuse the chosen board's returned `boardRef`. For invalid credentials, reconnect through the host's normal OAuth flow.

When the user asks to keep their private board in My Boards, wait for any active layout to finish, connect the account, and call `save_board_to_account` with the same reference. If the save reports a busy board, follow its job and retry. After success, give the user the returned account link and continue with the **same `boardRef`**, that account connected and the returned `revision`. The account copy can have a current layout and no job history. Use `get_board` to inspect that layout. Opening a private board or reading one through MCP does not claim it. Saving through a browser and authorizing the agent are separate actions.

### Existing-client compatibility

Existing tasks may have `guestToken` plus `boardId`, or `guestCreationKey` plus the exact original creation request. These remain valid compatibility forms; do not replace a working identity merely to adopt a new field. A creation using the older `guestCreationKey` also returns the equivalent `boardRef` for continued work. For feedback with a legacy guest session, an existing valid `guestToken` can attribute the report to that session. A token-only legacy task keeps using its token and board ID; the service cannot reconstruct its original creation secret. Keep legacy credentials private as well. The callable `start_guest_session` boundary remains for older clients, but it is not advertised as a normal setup step and is not a recovery operation. Do not repeat an uncertain start or create another session to bypass limits or a rejection.

Legacy `claim_guest_board` calls are retained for clients already coordinating a claim with a guest token. Such a client retains that token until the claim is known, uses normal account consent, and retries the same pending claim after authorization. Read the returned account board before more writes. New reference-based work uses `save_board_to_account` as described above instead.

## Permission and limits

Ordinary account work uses `boards:read`, `boards:write`, `boards:generate` and `boards:export`. Guest access supports one board with no lifetime cap on edits, layouts, checks, previews or exports. A null expiry means no scheduled expiration. Normal request-rate, board complexity, compute, plan and organization limits apply. Preserve the same board and credentials on a rejection. Report the concrete restriction.

## Delete a specified account board

Use `delete_board` only when the user explicitly asks to delete that account board. Clarify an ambiguous target. Deletion is permanent and cancels active jobs. The account must own the personal board or be an owner/admin in its organization. Deletion requires separate `boards:delete` OAuth consent. The installer and default client configurations retain the ordinary scopes. A client may need to reconnect or re-register to request deletion consent. Leave ordinary sign-in scopes unchanged. If the client cannot obtain consent, explain the limitation. Keep guest boards and other account boards outside this operation.

For installer-managed Codex connections without a configured OAuth client ID, the [public integration README](https://github.com/EasyGerber/easygerber-agent-plugin#delete-an-account-board) provides verified opt-in registration commands. They require fresh consent and leave default scopes unchanged. Do not apply that registration-reset procedure to other clients or fixed-client-ID connections.

Read the specified board with `get_board` and pass its `boardRef` and current `expectedRevision` to `delete_board`. Refresh the board if consent interrupts the operation or the revision conflicts. Only `{ boardId, deleted: true }` confirms success. `not_found` may mean the board is inaccessible or already absent. If the response is lost, report the outcome as uncertain.

## Send feedback with the user's agreement

When the user asks or agrees to send feedback, use `submit_feedback` with a new UUID `requestId`, a `category` of `bug`, `feature_request` or `general`, and the approved `message` (10–2000 characters after trimming). It can be sent anonymously or with the connected account. Keep raw diagnostics, transcripts, private links, board contents and credentials out of the report. The tool accepts text only.

Retry a lost response with the same ID, message, category and attribution. Observe returned rate-limit guidance. Return the successful receipt ID and timestamp. It confirms delivery to EasyGerber's private inbox. If the service is unavailable, offer a redacted draft for [GitHub Issues](https://github.com/EasyGerber/easygerber-agent-plugin/issues). Explain that posting there requires a GitHub account and makes the report public. Obtain the user's agreement to public posting first.
