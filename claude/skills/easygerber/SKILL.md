---
name: easygerber
description: Create, inspect, revise, export, or explicitly delete EasyGerber circuit boards, or submit user-requested EasyGerber feedback, using its remote MCP tools. Use for EasyGerber board work, bug reports, and feature requests. Ordinary firmware-only edits do not require this skill.
---

# EasyGerber board design

Use the connected tools and their current schemas. Use host sign-in when needed. Never request or read credentials.

1. Map the request and relevant firmware to signals, supplies and physical constraints. Resolve missing electrical choices. Use `search_parts` and verify facts, pins and geometry. Keep published catalog IDs, footprints and available 3D models. Include `boardRef` for a strict Part List.
2. For `create_board`, generate a private `boardRef` of `egbr1_` plus 32 cryptographically random bytes encoded as unpadded base64url. Send the name, complete schematic in `intent` and board size and placements in `boardEdits`. For repeated circuits, use `intent.blocks`. Inherit app defaults and hidden manufacturing constraints. Choose each printed label's side or exact position. Honor omissions.
3. Use `update_board` with the latest `expectedRevision`. Send only changed items in `boardEdits` or `intent.changes`. Include every connected pad for each changed part and position new parts. Use `get_board` for missing state. Preserve unrelated circuitry and labels.
4. Saves route and check automatically. While `pollAfterSeconds` is present, wait that interval and read `get_board`. Report draft `placementConflicts` and blocking issues in `validation`. A null check is unknown. Report nonblocking `placementIssues`. Move labels or parts for these warnings only at the user's request.
5. Use `export_board` for an editable `.egb` or a manufacturing ZIP. Return complete private links only to the user. Offer the guest `saveToAccount` link. Save to an account, delete a specified board, purchase or share publicly only on explicit request.

Keep the same `boardRef` across turns. Keep it and original arguments out of messages, logs and source files. Use a fresh UUID `requestId` for each new write that takes one. Retry lost responses with identical arguments and ID.

Use `submit_feedback` only with user agreement. Send only the approved message. Include `contactEmail` only with explicit consent for an anonymous reply. Get separate consent before posting publicly to GitHub Issues in the EasyGerber/easygerber-agent-plugin repository.

See [the workflow](references/workflow.md) for examples, placement, undo, account access, permissions and recovery.
