---
name: easygerber
description: Create, inspect, revise, export, or explicitly delete EasyGerber circuit boards, or submit user-requested EasyGerber feedback, using its remote MCP tools. Use for EasyGerber board work, bug reports, and feature requests; ordinary firmware-only edits do not require this skill.
---

# EasyGerber board design

Use the connected EasyGerber tools and their current schemas. Hosts may prefix tool names. For setup, direct the user to https://easygerber.com/agents. Use the host sign-in flow. Never ask for credentials in chat or read them from project files.

## Build or revise a board

1. Identify signals, supplies, connectors and physical constraints from the request and relevant firmware. Send only the board data needed. Resolve missing electrical choices that affect the design.
2. Use `search_parts` with known filters and electrical requirements. Check the returned facts and pins. If the selected part lacks needed information, call `get_part` or consult its datasheet at the specified operating conditions. Preserve published catalog IDs, pins, footprints and available 3D models. Include the board's `boardRef` on lookups for a strict Part List.
3. For a new board, generate one private `boardRef` as `egbr1_` followed by 32 cryptographically random bytes encoded as unpadded base64url. Call `create_board` with it, a fresh UUID `requestId`, a name, the complete schematic in `intent`, and the board size and every footprint position in `boardEdits`. EasyGerber routes between your placements. Use app defaults for other settings and hidden manufacturing constraints, including for test coupons.
4. For an existing board, use its current revision with `update_board`. Read `get_board` if you need the latest revision or schematic. Send `boardEdits` for a physical change. For a board-etched 2.4 GHz antenna, use `boardEdits.printedAntennas` as described in [the workflow](references/workflow.md). For a schematic change, start from the returned `intent` and include everything to keep.
5. Choose each printed label's position. Honor requests for all, none or selected labels. Otherwise prioritize connectors, ICs, switches and serviceable parts where space permits. Report nonblocking `placementIssues` from saves, checks or exports. Move a label or part to resolve a warning only at the user's request.
6. A save normally returns the routed board and its check. Report any blocking issues from `validation`. If it returns `pollAfterSeconds`, follow the returned generation `id` with `get_generation`. Use `get_board({ boardRef, includePreview: true })` for a picture of the current layout. Return the requested board link or export. For a guest board, also offer the returned `saveToAccount.label` and complete `saveToAccount.url` so the user can find it in My Boards.

The [workflow reference](references/workflow.md) includes tested create and edit examples, placement, a table for interpreting save results, undo, and the differences between a manufacturing ZIP and an editable `.egb` backup.

## Access and recovery

Use the valid connected account when present. Public catalog search and a new private board can start anonymously. Use `list_boards` to find an existing account board and keep its returned `boardRef`. New account boards are personal unless organization work is requested. Use `get_profile` when identity matters and `list_organizations` when choosing an organization.

Keep `boardRef`, the original creation request and its `requestId` in private tool state across executions. If the first response is lost, replay the identical request. Generate a new request ID for changed arguments. The private viewer URL is for the user. Keep the reference itself out of messages, source files and logs. For missing access, recover the original reference or reconnect the owning account. A rejected credential needs reconnection.

When the user asks to keep a private board in their account, wait for any running layout and call `save_board_to_account` while connected to that account. Return the account board link. Continue using the **same `boardRef`** and the returned `revision`. A saved account copy can have a current layout and an empty job history.

## Deletion and feedback

Use `delete_board` only for an explicit request to delete a specified account board. It needs separate `boards:delete` consent, appropriate ownership and a current revision. Only `{ boardId, deleted: true }` confirms deletion. Keep private guest boards out of this flow.

Use `submit_feedback` only when the user requests or agrees to send feedback. Send the approved message and return its receipt. Keep transcripts, diagnostics, board data and private links out of the report. Feedback can be anonymous. If the service is unavailable, offer [GitHub Issues](https://github.com/EasyGerber/easygerber-agent-plugin/issues) and get the user's agreement before posting publicly. The workflow covers recovery, limits and permissions.

Older clients may still use `guestToken`, `guestCreationKey`, or explicit guest-start/claim calls. These are compatibility inputs, not setup steps for new work. Preserve an existing task's valid access and follow the workflow reference when continuing such a task.

Keep board and export links private to the user. Purchasing fabrication and public sharing require separate instructions.
