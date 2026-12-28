# EasyGerber: AI PCB design, layout, and routing

[![Installer smoke tests](https://github.com/EasyGerber/easygerber-agent-plugin/actions/workflows/installer.yml/badge.svg)](https://github.com/EasyGerber/easygerber-agent-plugin/actions/workflows/installer.yml)

Describe a circuit or share your firmware pinout, and your AI agent designs the board with EasyGerber. Your agent places catalog parts and EasyGerber routes the copper on up to eight layers. Download Gerber, drill, BOM, placement, or editable board files. Guest boards need no account.

This repository holds what your agent needs to connect: settings for each client, the EasyGerber workflow skill, icons, and a small installer for Codex.

Version 0.3.24 · [npm package](https://www.npmjs.com/package/@easygerber/agent-plugin) · [MIT license](https://github.com/EasyGerber/easygerber-agent-plugin/blob/HEAD/LICENSE) · [Docs and support](https://easygerber.com/agents)

**New in 0.3.24** · Design a plug-in card with gold fingers, add solder pads for wires, and set net voltages for spacing checks. [EGT-4.1 Orion](https://www.easygerber.com/blog/egt-4-1-orion) includes three cards you can explore. Boards with gold fingers currently export only as editable `.egb` files.

## Start without signing up

Connect any MCP client to EasyGerber's hosted server:

```text
https://www.easygerber.com/api/mcp
```

Your agent can search parts and create a board right away, with no account, API key, or token to set up. Sign in when you want boards saved to your account.

Clients that must sign in during setup (Grok, Cursor, and Antigravity) use `https://www.easygerber.com/api/mcp/account` instead. The two URLs have separate sign-ins, so don't copy tokens between them. For a guest connection, leave authentication unset. A saved sign-in that stops working asks you to sign in again; it never falls back to guest mode.

## Updating an older MCP client

For new integrations, use `boardRef` for board operations. Keep the same private reference and request ID when retrying a creation. For an existing account board, use the reference returned by `list_boards`. Keep existing guest credentials private and use the original connection to save that board to your account before retiring the connection.

Older board ID and guest credential inputs remain supported. We’ll give at least 90 days’ notice before retiring them. No removal date has been set.

## Install

| Client | Install with |
| --- | --- |
| [ChatGPT and native Codex plugins](#chatgpt-and-native-codex-plugins) | OpenAI's plugin directory |
| [Claude](#claude) | Claude's directory, or the `claude` folder in Claude Code |
| [Codex in VS Code or the terminal](#codex-in-vs-code-or-the-terminal) | The npm installer |
| [VS Code Chat](#vs-code-chat) | Visual Studio Marketplace |
| [Cursor](#cursor) | This repository as a plugin folder |
| [Gemini CLI](#gemini-cli) | `gemini extensions install` |
| [Cline](#cline) | A remote MCP server |
| [Antigravity](#antigravity) | `agy plugin install` |
| [Kiro](#kiro) | The `kiro` power folder |
| [Devin](#devin) | This repository as a local plugin |
| [Factory Droid](#factory-droid) | This repository's plugin marketplace |
| [Grok](#grok) | A custom connector |

Use one EasyGerber connection per client, and keep your client's tool approvals on.

### ChatGPT and native Codex plugins

Install EasyGerber from OpenAI's plugin directory in ChatGPT or the Codex app. It starts as a guest; sign in to EasyGerber when you want your saved boards. For a custom connector that must sign in during setup, use the account URL instead.

### Claude

In Claude chat and Cowork, add EasyGerber from Claude's directory. It starts as a guest.

In Claude Code 2.1.281 or newer, load the plugin from a checkout of this repository:

```sh
claude --plugin-dir ./claude
```

Use `/mcp` to see the connection and to sign in to your EasyGerber account.

### Codex in VS Code or the terminal

Requires Node.js 22 or newer.

```sh
npx @easygerber/agent-plugin@latest setup
```

Setup installs the EasyGerber skill in `~/.agents/skills/easygerber` and adds an `easygerber` server to `~/.codex/config.toml` (or `$CODEX_HOME/config.toml`). It keeps your other settings and changes no project files. Add `--dry-run` to see the changes first, and run `doctor` later to check the installation. Restart Codex afterward.

To work with your saved account boards, sign in:

```sh
codex mcp login easygerber
```

Sign-in requests `boards:read`, `boards:write`, `boards:generate`, `boards:export` and `offline_access` for boards and saved Part Lists. Board deletion requires separate permission. The installer never asks for, reads, or stores your tokens.

### VS Code Chat

Install **EasyGerber** from the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=easygerber.easygerber), or run:

```sh
code --install-extension easygerber.easygerber
```

Open a new Chat session in Agent mode and type `/easygerber` to load the workflow.

### Cursor

From a checkout of this repository, start the Cursor CLI with the plugin:

```sh
agent --plugin-dir .
```

Enter `/mcp`, select **Easygerber (plugin)**, and choose **Manage Server → Login**. Cursor uses the account URL, so you sign in before the tools appear.

### Gemini CLI

```sh
gemini extensions install https://github.com/EasyGerber/easygerber-agent-plugin
```

Accept the install prompt, restart any open Gemini session, and check the connection with `gemini mcp list`. You don't need an EasyGerber account or API key to start; Gemini's own sign-in is separate. For your saved boards, run `/mcp auth easygerber` in Gemini. An `easygerber` server or skill already in your Gemini settings can take precedence over the extension.

### Cline

In Cline, open **MCP Servers → Remote Servers**, name the server **EasyGerber**, enter `https://www.easygerber.com/api/mcp`, choose **Streamable HTTP**, and select **Add Server**. Leave authentication unset.

Or use the Cline CLI:

```sh
cline mcp add easygerber https://www.easygerber.com/api/mcp --transport http --yes
```

Or open **Configure MCP Servers** and add this entry to the `mcpServers` object, keeping your other servers:

```json
{
  "mcpServers": {
    "easygerber": {
      "type": "streamableHttp",
      "url": "https://www.easygerber.com/api/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Keep `"type": "streamableHttp"`: without it, Cline uses the older SSE transport. If an `easygerber` entry already exists, check it instead of adding a second one.

Then check that EasyGerber tools such as `search_parts`, `get_part`, and `create_board` appear. For an installation-only check, stop there: don't start a guest session, change a board, or export files.

### Antigravity

```sh
agy plugin install https://github.com/EasyGerber/easygerber-agent-plugin
agy
```

When Antigravity asks, sign in to EasyGerber and choose **Allow access**. Use `/mcp` to check the connection.

### Kiro

In Kiro, open **Powers → Add Custom Power** and import the [`kiro` folder](https://github.com/EasyGerber/easygerber-agent-plugin/tree/main/kiro). Or, from a checkout of this repository:

```sh
kiro-cli --v3 powers install ./kiro
kiro-cli --v3
```

The power starts as a guest. For account work and saving a guest board, follow the [Kiro README](https://github.com/EasyGerber/easygerber-agent-plugin/tree/main/kiro#readme).

### Devin

With the Devin CLI signed in, from a checkout of this repository:

```sh
devin plugins install --local .
devin
```

Start a new session and type `/easygerber:easygerber` to load the workflow. Devin documents `devin mcp login easygerber` for signing in to EasyGerber.

### Factory Droid

```sh
droid plugin marketplace add EasyGerber/easygerber-agent-plugin
droid plugin install easygerber@easygerber-agent-plugin --scope user
```

If `droid plugin marketplace list` shows a different marketplace name, use that name after the `@`.

### Grok

In Grok, open **Plugins → New Connector → Custom**, name the connector **EasyGerber**, and enter `https://www.easygerber.com/api/mcp/account`. Sign in and choose **Allow access**. Then ask Grok to open a saved board by its EasyGerber URL.

## Try it

- “Create a small 3.3 V LED board, show a preview, and export the manufacturing files.”
- “Use EasyGerber to create a board from the pin assignments in this firmware.”
- “Open this saved EasyGerber board: [board URL]. Rename it to LED indicator.”

## Guest boards and your account

As a guest, you can create one board per session, then edit, lay out, check, preview, and export it, including manufacturing ZIPs and editable `.egb` backups. Guest boards have no expiry date or lifetime limit; normal rate limits apply.

- **Keep the private link private.** It opens your board, and anyone with the complete link can use it. Don't post it in public messages or repositories.
- **Save the board to your account** with **Save to My Boards** in the viewer, or connect your account and ask your agent to save it there.
- **Download links keep working.** An export link returns the files as they were exported, even after later edits, until the link is revoked or the file is deleted.

Signing in on the website doesn't sign in your agent: account work needs the agent's own sign-in. Signed-in work follows your account's plan limits, billing, and organization permissions. Agents get the full board workflow from the EasyGerber skill and the server's instructions.

## Saved Part Lists

Connect your account and ask your agent to use a saved list by name or to find the parts on your list. For example, “Use every part in my Motor Controller list.” Reading a list leaves the board's saved selection unchanged.

Apps with board editing access can also create and edit saved Part Lists, including apps you’ve already connected. Ask your agent directly, for example “Add these two parts to my Motor Controller list.” Your organization role still applies. Review or disconnect apps in [Connected apps](https://easygerber.com/account/connections).

Read-only connections stay read-only. Clients can also request the separate `part_lists:write` permission during authorization to edit lists without board editing access. Your agent will ask before replacing the full contents. To delete a list, use the Part Lists page on the website.

## Delete an account board

Deleting a board is permanent: there's no restore, and it cancels jobs running on the board. Your agent deletes a board only when you explicitly ask, and only the board you name.

Deletion needs an extra permission, `boards:delete`, that the default setup doesn't request. You must own the board or be an owner or admin of its organization. Guest boards can't be deleted this way.

For the Codex installer's `easygerber` connection, sign in again with the extra permission (checked with Codex CLI `0.163.0-alpha.10.2`):

```sh
codex mcp logout easygerber
codex mcp login easygerber \
  --scopes boards:read,boards:write,boards:generate,boards:export,boards:delete,offline_access \
  --oauth-client-registration dcr
```

This registers a new client and asks for fresh consent, for this sign-in only: the scopes in `config.toml` stay as they are, and logging out doesn't revoke the earlier grant on the server. These commands are only for the Codex installer's connection. Other clients, and connections with a fixed OAuth client ID, need their own way to request the extra permission.

Only a `{ boardId, deleted: true }` response confirms a deletion. A `not_found` result doesn't.

## Send feedback

Ask your agent to send EasyGerber a bug report, feature request, or other feedback. It sends a message you approve, 10 to 2,000 characters, and never attaches transcripts, board files, credentials, or private links. You get a receipt ID, which isn't a promise of a reply.

You can submit anonymously without an account or guest session. If you'd like a reply, you can explicitly ask your agent to include an email address with that report. Sharing it is optional and may identify you to EasyGerber administrators.

If your agent can't reach EasyGerber, open a [GitHub issue](https://github.com/EasyGerber/easygerber-agent-plugin/issues). Issues are public, so leave out email addresses, credentials, private links, and confidential board data.

## Update and remove

For the Codex installer, run setup with the new version and restart Codex:

```sh
npx @easygerber/agent-plugin@latest setup
```

Setup only updates files it installed that you haven't changed. If it finds a changed file or a conflicting `easygerber` entry, it stops and leaves them alone. To remove the plugin:

```sh
npx @easygerber/agent-plugin@latest uninstall
```

Uninstall removes only the unchanged files and connection it installed. It doesn't sign you out: revoke access in Codex or EasyGerber. Both commands accept `--dry-run`.

If npm doesn't have a release yet, install it from a checkout of that release's tag: run `npm install --ignore-scripts --no-package-lock`, then `node bin/easygerber.mjs setup`.

For Gemini CLI, run `gemini extensions update easygerber`. For clients that load this repository's folders, update your checkout and reload the plugin. Directory listings update through their own directory. Start a new chat after updating: EasyGerber's tools update on the server, but an installed skill changes only when you update the plugin.

## Network and data

The integration connects directly to EasyGerber at `https://www.easygerber.com/api/mcp`, or `/api/mcp/account` for Grok, Cursor, and Antigravity. Tool requests contain what you approve for your task: board requirements, chosen parts, schematic edits, board and organization IDs, and feedback. EasyGerber keeps agent activity analytics for one year, including a guest board's history after you save it to an account. The installer doesn't upload your code, read environment files, run install scripts, or collect telemetry.

[Docs and support](https://easygerber.com/agents) · [Privacy policy](https://easygerber.com/privacy) · [Terms](https://easygerber.com/terms)

## License

MIT. The license covers this integration package, not the hosted service or EasyGerber's private engines.
