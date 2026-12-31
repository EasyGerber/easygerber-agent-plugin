---
name: easygerber
description: Design a printed circuit board (PCB) with EasyGerber, from schematic and real catalog parts to a routed layout, 3D preview and Gerber files. Use when someone wants a circuit board designed, laid out, routed or made from an idea, a breadboard project, a parts list or firmware pin assignments, or wants Gerber files for one. Also use to edit, check, export or explicitly delete EasyGerber boards, manage saved Part Lists, or send EasyGerber feedback the user asked for. Ordinary firmware-only edits do not require this skill.
---

# EasyGerber board design

Use the connected tools and their current schemas. If the EasyGerber tools are missing, ask the user to connect EasyGerber under Connectors on the plugin's page, or with `/mcp` in Claude Code, then continue. Use host sign-in when needed. Never request or read credentials.

For saved Part Lists use `get_saved_part_list`. Use the obvious match without asking. Only on explicit request, use `create_saved_part_list` or `update_saved_part_list`. On `confirmation_required`, show the proposed change and wait for approval before retrying. A list edit leaves the board unchanged.

1. Map the request and relevant firmware to signals, supplies and physical constraints. Resolve missing electrical choices. Use `search_parts` and verify facts, pins and geometry. Keep published catalog IDs, footprints and available 3D models. Include `boardRef` for a strict Part List.
2. For `create_board`, generate a private `boardRef` of `egbr1_` plus 32 cryptographically random bytes encoded as unpadded base64url. Send the name, complete schematic in `intent` and board size and placements in `boardEdits`. For repeated circuits, use `intent.blocks`. Inherit app defaults and hidden manufacturing constraints. Choose each printed label's side or exact position. Honor omissions.
3. Use `update_board` with the latest `expectedRevision`. Send only changed items in `boardEdits` or `intent.changes`. Include every connected pad for each changed part and position new parts. Use `get_board` for missing state. Preserve unrelated circuitry and labels.
4. Saves route and check automatically. While `pollAfterSeconds` is present, wait that interval and read `get_board`. Report draft `placementConflicts` and blocking issues in `validation`. A null check is unknown. Report nonblocking `placementIssues`. Move labels or parts for these warnings only at the user's request.
5. Use `export_board` for an editable `.egb` or a manufacturing ZIP. Return complete private links only to the user. Offer the guest `saveToAccount` link. Save to an account, delete a specified board, purchase or share publicly only on explicit request.

For EGT-4.1 Orion, use `boardEdits.goldFingers` for card edges and `boardEdits.solderPads` for soldered wires. Both connect directly to named nets. Set `voltage` on connections only from known signed DC or sinusoidal AC RMS values. Voltage spacing applies between rated nets. Gold fingers are included in editable `.egb` files and manufacturing ZIPs. Remind the user to confirm the contact finish and any bevel with their fabricator.

Keep the same `boardRef` across turns. Keep it and original arguments out of messages, logs and source files. Use a fresh UUID `requestId` for each new write that takes one. Retry lost responses with identical arguments and ID.

Use `submit_feedback` only with user agreement. Send only the approved message. Include `contactEmail` only with explicit consent for an anonymous reply. Get separate consent before posting publicly to GitHub Issues in the EasyGerber/easygerber-agent-plugin repository.

See [the workflow](references/workflow.md) for examples, placement, undo, account access, permissions and recovery.
