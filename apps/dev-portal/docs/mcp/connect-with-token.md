---
id: connect-with-token
title: Connect with a personal access token
sidebar_label: Connect with a token
description: Connect an MCP client to Tape with a personal access token instead of signing in, for headless use, narrower access, or clients without OAuth support.
---

import ReadOnlyTokenPng from '@site/static/docs/mcp/connect-with-token/read-only-token.png';
import MediaFrame from '@site/src/components/media-frame/media-frame.component';

Connect an MCP client to Tape with a personal access token instead of [signing in](/docs/mcp/connect).

Point the client at the endpoint, and have it send the [personal access token](/docs/api/personal-access-tokens) as a header on every request:

```
https://mcp.tapeapp.com/mcp
```

```http
Authorization: Bearer tape_pat_0a1b2c3d...
```

The MCP server reads only the `Authorization` header with the `Bearer` scheme. The Developer API also accepts a token in `X-Tape-Auth-Api-Key` or with `Basic`, but the MCP server ignores both and treats the request as having no token.

## When to use a token

| Situation                                                                 | Why a token                                                                                                     |
| ------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| The assistant should reach only *some workspaces or apps*               | You can limit a token to selected workspaces and apps. A sign-in reaches everything you can                     |
| The assistant should be *read-only*, or hold fewer capabilities         | You pick a token's capabilities one by one. A sign-in grants every capability the Tape MCP tools use            |
| It runs *without a browser*, for example on a server, in a CI job, or through the Claude API | Signing in needs a person at a browser. You configure a token once                         |
| The client can't sign in to remote MCP servers                            | A token only needs the client to send a header, or the [`mcp-remote`](#claude-desktop) bridge                   |

Guests can't connect an MCP client either way. They can't sign in from a client, and they can't create a personal access token. A token created before someone became a guest stops working until they're a member again.

A token connection and a signed-in connection see the same tools. A token limits them to the capabilities and content access you chose. When a capability is missing, a tool on a token fails, and you create a new token. On a sign-in, your client asks you to approve more access.

The server doesn't check a token when the client connects. It passes the token on, and the Developer API checks it on every tool call. So a wrong token still connects and lists the tools, and the first tool call fails.

## Step 1: Create a token {#before-you-start}

Create a token for this client as described in [Create a token](/docs/api/personal-access-tokens#create-a-token). Open **Settings** (select your organization name) or **Preferences** (select your profile picture), then select **Features** → **Developer** → **Personal access tokens** → **New token**. The token sets what the connection may do and reach.

- **Token name**, for example "Read-only assistant".
- **Content access.** Keep **All** or select only the workspaces and apps the assistant may reach.
- **Capabilities.** Clear **All**, then select only what the assistant needs. For a read-only assistant, that's **Read apps** and **Read records** (`apps:read`, `records:read`). For more, see [Choose capabilities](#choose-capabilities).

Select **Create token** and copy the token. Tape shows it only once. You can't change a token's content access or capabilities after you create it.

<MediaFrame caption="This token can only read apps and records."><img src={ReadOnlyTokenPng} alt="New personal access token dialog with two read capabilities." /></MediaFrame>

:::caution Treat the token like a password
Keep the token out of the config file, and use the environment variable shown for your client. Never commit a config file that contains a token, and revoke the token if it may have leaked.
:::

## Step 2: Add Tape to your client {#add-tape-to-your-client}

Pick your client below. Each one sends the token in the `Authorization` header.

### Claude Code {#claude-code}

Client documentation is in [Claude Code MCP](https://code.claude.com/docs/en/mcp).

```shell
claude mcp add --transport http tape https://mcp.tapeapp.com/mcp \
  --header "Authorization: Bearer tape_pat_0a1b2c3d..."
```

Add `--scope user` to make the server available in every project. Add `--scope project` to write it into the repository's `.mcp.json`. Since your team shares that file, use an environment variable there instead of the token itself.

### Cursor (now Grok Build) {#cursor}

Cursor is now called Grok Build. The file `.cursor/mcp.json` works in both. Client documentation is in [Grok Build MCP](https://docs.grok.com/build/agents-window/mcp).

1. Create `.cursor/mcp.json` in your project, or `~/.cursor/mcp.json` to use Tape in every project.
2. Paste the configuration below.
3. Set `TAPE_PAT` in your shell profile instead of writing the token into the file. The app gets the variable when you start it from a new terminal window with the `cursor` command. An app started from the Dock or Start menu may not see it. See [Troubleshooting a token connection](#troubleshooting-a-token-connection).
4. Save the file, *quit the app* and start it again from the terminal. Tape then appears under **Customize** in the sidebar.

```json title=".cursor/mcp.json"
{
  "mcpServers": {
    "tape": {
      "url": "https://mcp.tapeapp.com/mcp",
      "headers": {
        "Authorization": "Bearer ${env:TAPE_PAT}"
      }
    }
  }
}
```

### VS Code (GitHub Copilot) {#vs-code-github-copilot}

Client documentation is in [VS Code MCP servers](https://code.visualstudio.com/docs/agent-customization/mcp-servers).

1. Create `.mcp.json` at the root of your workspace and paste the configuration below. Edit the file directly. VS Code reads the token from the `TAPE_PAT` environment variable, so no secret goes into the file.
2. Set `TAPE_PAT` in your shell profile, then start VS Code from that shell (`code .`) so it inherits the variable. A VS Code started from the Dock or Start menu doesn't see it. See [Troubleshooting a token connection](#troubleshooting-a-token-connection).
3. Open the Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`), run **MCP: List Servers**, and start the Tape server.

```json title=".mcp.json"
{
  "mcpServers": {
    "tape": {
      "type": "http",
      "url": "https://mcp.tapeapp.com/mcp",
      "headers": {
        "Authorization": "Bearer ${TAPE_PAT}"
      }
    }
  }
}
```

The older `.vscode/mcp.json` format, with `servers` and an `inputs` prompt for the token, is being [phased out by VS Code](https://code.visualstudio.com/docs/agents/reference/mcp-configuration).

### Claude Desktop {#claude-desktop}

Custom connectors in Claude Desktop and on claude.ai normally connect by signing in. To use a token instead and keep it on your own machine, bridge to the endpoint with [`mcp-remote`](https://www.npmjs.com/package/mcp-remote). It runs locally over stdio and forwards to the HTTP endpoint with your header.

1. Add the configuration below to your `claude_desktop_config.json`.
2. Restart Claude Desktop.

```json title="claude_desktop_config.json"
{
  "mcpServers": {
    "tape": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp.tapeapp.com/mcp",
        "--transport",
        "http-only",
        "--header",
        "Authorization:${TAPE_AUTH_HEADER}"
      ],
      "env": {
        "TAPE_AUTH_HEADER": "Bearer tape_pat_0a1b2c3d..."
      }
    }
  }
}
```

Two details in this snippet are deliberate:

- **`--transport http-only`.** Tape speaks Streamable HTTP and has no SSE endpoint, so the default SSE fallback finds nothing.
- **`Authorization:${TAPE_AUTH_HEADER}` with no space, and `Bearer ` inside the variable.** Claude Desktop on Windows and Cursor break arguments that contain spaces. Keeping the space inside the environment variable avoids this. On macOS and Linux, you can write `"Authorization: Bearer ${TAPE_PAT}"` directly.

The same configuration works in any other stdio-only client.

### Devin Desktop (formerly Windsurf) {#windsurf}

Client documentation is in [Devin Local customizations](https://docs.devin.ai/desktop/devin-local/customizations). For the Windsurf plugin in JetBrains editors, see [Windsurf Cascade MCP](https://docs.devin.ai/windsurf/plugins/cascade/mcp).

1. Open `~/.config/devin/mcp_config.json` (`%AppData%/devin/mcp_config.json` on Windows). In Devin Desktop, you reach it under **Customize** → **MCPs** → **This computer**. In the JetBrains plugin, choose **Open MCP config file** in Cascade's MCP menu.
2. Add the configuration below.
3. Set `TAPE_PAT` in your shell profile, and start the app from that shell so it inherits the variable, in Devin Desktop with `devin-desktop .`. To install that command, run **Shell Command: Install 'devin-desktop' command in PATH** from the command palette. An app started from the Dock or Start menu doesn't see the variable. See [Troubleshooting a token connection](#troubleshooting-a-token-connection).
4. Save the file and refresh the list of MCP servers.

```json title="mcp_config.json"
{
  "mcpServers": {
    "tape": {
      "url": "https://mcp.tapeapp.com/mcp",
      "headers": {
        "Authorization": "Bearer ${env:TAPE_PAT}"
      }
    }
  }
}
```

The header name must be exactly `Authorization`. The value must be `Bearer ` followed by the token, with the space.

### Codex

Client documentation is in [Codex MCP](https://learn.chatgpt.com/docs/extend/mcp).

Add the server to `~/.codex/config.toml`, or to `.codex/config.toml` for a single project that you've marked as trusted in Codex. Codex reads the token from an environment variable when it connects and sends it as `Authorization: Bearer`.

```toml title="~/.codex/config.toml"
[mcp_servers.tape]
url = "https://mcp.tapeapp.com/mcp"
bearer_token_env_var = "TAPE_PAT"
```

Export `TAPE_PAT` before you start Codex. If the variable is unset or empty, the server fails to start. This setup needs Codex 0.46.0 or newer, so upgrade an older version first.

### Claude API

Client documentation is in [MCP connector](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector).

The Messages API calls the Tape MCP Server directly through its MCP connector. Declare the server and reference it from a toolset:

```json
{
  "model": "claude-opus-5-5",
  "max_tokens": 4096,
  "mcp_servers": [
    {
      "type": "url",
      "name": "tape",
      "url": "https://mcp.tapeapp.com/mcp",
      "authorization_token": "tape_pat_0a1b2c3d..."
    }
  ],
  "tools": [{ "type": "mcp_toolset", "mcp_server_name": "tape" }],
  "messages": [{ "role": "user", "content": "Which of my apps have records created this week?" }]
}
```

Send the beta header `anthropic-beta: mcp-client-2025-11-20`. Both halves are required. The API rejects `mcp_servers` without a matching `mcp_toolset` entry.

### Any other MCP client

Configure a *remote Streamable HTTP server* with one custom header. Most clients accept a variation of:

```json
{
  "mcpServers": {
    "tape": {
      "url": "https://mcp.tapeapp.com/mcp",
      "headers": {
        "Authorization": "Bearer tape_pat_0a1b2c3d..."
      }
    }
  }
}
```

If the client speaks stdio only, use the `mcp-remote` bridge shown under [Claude Desktop](#claude-desktop). There's no SSE endpoint to fall back to, and Tape answers `GET` with `405`.

To test the endpoint by hand, point the [MCP Inspector](https://github.com/modelcontextprotocol/inspector) at `https://mcp.tapeapp.com/mcp` and add the `Authorization` header there.

## Step 3: Check the result {#check-the-result}

1. **Ask the assistant which Tape tools it has.** A populated tool list shows that the client reaches the server. It doesn't show that the token works, because listing the tools needs no token.
2. **Ask it which Tape account it's connected as**, for example "Which Tape user and organization are you connected as?" The assistant calls `tape-fetch` with `type: "self"`, which needs no capability. The answer names your user and organization. This is the first call that checks the token.
3. **Ask it which tools the token can use.** The tool list from step 1 shows every tool, whatever the token's capabilities. The `self` answer has three parts that tell you more:
   - `authentication` names the method, the token's capabilities in `scopes`, and its `content_access`. `scopes: null` means a legacy user API key, which no capability limits, and `[]` a token that may do nothing.
   - `current_tool_access` marks each tool `available` or `unavailable`, with the `missing_scopes` to add. A tool that works without some capabilities lists them as `conditional_scopes`. `tape-fetch` can be `partial`, with a status for each `type`.
   - `available` means only that the capabilities don't block the tool. Content access and roles still apply. `unavailable` is reliable.

Getting `401`, or does the client ask you to sign in? See [Troubleshooting a token connection](#troubleshooting-a-token-connection).

## Choose capabilities {#choose-capabilities}

Grant only what the assistant needs:

| You want the assistant to…                       | Grant                                     |
| ------------------------------------------------ | ----------------------------------------- |
| List apps and read views                         | `apps:read`                               |
| Search apps or records                           | `apps:read` for apps, `records:read` for records |
| Read records and their field values              | `records:read`                            |
| List records shared with you                     | `records:read`                            |
| Create records                                   | `apps:read` + `records:edit`              |
| Update records                                   | `records:read` + `records:edit` (+ `apps:read`) |
| Upload files                                     | `records:edit`                            |
| Read comments and replies on records             | `records.comments:read`                   |
| Post comments on records                         | `records.comments:edit`                   |
| Create database apps (with their fields), dashboards, forms and views | `apps:edit`          |
| Read dashboards, forms and record layouts        | `apps:read`                               |
| Change blocks of dashboards, forms and record layouts, or record layouts themselves | `apps:edit` |
| Change existing apps, or add fields to them      | `apps:read` + `apps:edit`                 |
| Change an existing view                          | `apps:edit`                               |
| Look up other users in your organization         | `organization:read`                       |
| Read the workspaces you belong to                | `workspaces:read` (+ `apps:read` for their apps) |
| Create and change workspaces                     | `workspaces:edit`                         |
| See automations, their setup and their run history, including credentials for connected systems | `automations:read` |
| Create, change, activate or pause automations    | `automations:edit`                        |
| Trigger an automation manually                   | `automations:run`                         |

A capability is necessary, never enough on its own. Your own permissions, the token's content access and some roles apply on top.

:::note Why does a write fail with only an edit capability?
[Editing doesn't include reading](/docs/api/capabilities#four-rules-worth-knowing), and some write tools read before they write. Pair them, as the table does.

Updating a record reads the app's schema only when you set a field that has no value yet. Without `apps:read`, a token updates many records and then fails on one.

Search [narrows its results instead of refusing](/docs/api/capabilities#four-rules-worth-knowing). With only `apps:read`, it returns no records and no error. Grant both if the assistant should search across everything.
:::

:::note Why do automations still fail with the right capability?
`tape-run-automation` checks only `automations:run`. But automation IDs come from `tape-get-automations` or `tape-get-runs`, and reading one uses `tape-fetch`. All of them need `automations:read`, so pair them.

*Every* automation route also requires the **Admin** role in the app's workspace, which no capability replaces. Without it, `tape-get-automations` returns an *empty page and no error*. That means "none you administrate", not "none exist". So does `tape-get-runs` without a workspace, app or automation filter. With one of these filters it answers "not found". Everything else, including `tape-fetch` with `type: "automation"` or `type: "automation_run"`, answers "not found".
:::

A *read-only assistant* (`apps:read` and `records:read` only) can't read comments, see automations, list workspaces or look up colleagues. Tape *refuses these calls instead of answering partially*. Add `records.comments:read`, `automations:read`, `workspaces:read` and `organization:read` for whichever of these the assistant should reach.

:::caution `workspaces:edit` reaches further than the MCP tools do
No MCP tool deletes a workspace. But in any other client or script that uses the token, `workspaces:edit` covers *deleting a workspace, and with it every app and record inside*. Grant it only to a token that needs to create or change workspaces.

Creating a workspace also requires a token whose [content access](/docs/api/personal-access-tokens#content-selection) is **All**, and an organization role that permits creating workspaces. Changing a workspace requires the **Admin** role in it.
:::

### Automations run with their own access {#automations-run-as-their-owner}

:::caution `automations:run` reaches beyond the token
An automation runs with its own access. When someone creates or saves it, it gets access to every workspace where that person has the **Admin** role, also to workspaces your token can't reach. Triggering one can change *and delete* data in apps outside your token's content access, send email in someone else's name, call external systems, and run custom code. The tool's arguments don't show what the automation does.

Grant it only when the assistant needs to trigger automations, and read the automation before you run it. A *paused automation can still run this way*, because pausing stops only its trigger.

`automations:run` neither implies nor requires `automations:read` or `automations:edit`.
:::

## Limit what a token reaches {#content-access}

A token with selected content reaches only those workspaces and apps. A selected workspace covers every app in it, also apps added later.

- **Outside the selection, Tape answers "not found".** It answers the same for an ID that doesn't exist. Through MCP, the tool error says the item is not found or outside this token's content selection. Retrying doesn't help. Widen the selection with a new token, or use one with access to all content.
- **Listings return fewer results** instead of an error. Some calls refuse instead, for example `tape-get-apps` with a `workspace_id` outside the selection.
- **Calls that name a target are checked too**, for example the workspace you create an app in.
- **Creating a workspace needs All.** A new workspace has no parent a selection could name.

## Troubleshooting a token connection

**The client can't connect, reports `401`, or asks you to sign in to Tape even though you configured a token.**
The `Authorization` header doesn't reach the server, so Tape answers `401` and invites the client to sign in. Don't complete that sign-in if you meant to use a token. It connects without the token's limits. Check these points:

- The header name is exactly `Authorization`.
- The value starts with `Bearer `, including the space.
- If you used an environment variable, it's set in the environment the client was launched from. An unset variable can leave an empty `Bearer ` value, which counts as no token. Claude Code sends the placeholder itself instead, for example `${TAPE_PAT}`. It then connects, but the tools fail with `Invalid API key`. GUI apps often don't inherit a shell profile.

**Tools fail with `Error: the Tape API rejected the request` and `Invalid API key`.**
The token reached Tape, and Tape refused it. It's wrong, revoked, expired, or was altered on the way. Send it *verbatim*, with the `tape_pat_` prefix in lower case.

**A tool fails with an error naming a missing capability.**
The error reads `Error: the Tape API refused the request`, names the capability, for example `apps:read`, and says to create a new token. The token lacks a [capability](/docs/api/capabilities) the tool needs, and capabilities are fixed at creation. A token never gets the sign-in prompt for more access. Create a new token with the capability, switch the client over, and revoke the old one. See [Choose capabilities](#choose-capabilities).

**A tool answers "not found" for something you know exists.**
Check the ID and the `type` you sent, and the token's [content access](#content-access). The token reaches nothing outside it. Every automation route requires the **Admin** role in the app's workspace. Without it, reading or changing one automation or run answers "not found". So does `tape-get-runs` filtered by a workspace, app or automation. The listings return an empty page instead. A record or app you can't reach may also be refused with a permission error. For a workspace, the error names the role or membership you need. For other causes, see [Troubleshooting](/docs/mcp/connect#troubleshooting).

## Revoking a token

Open **Settings** (select your organization name) or **Preferences** (select your profile picture), then select **Features** → **Developer**, and revoke the token there. See [Revoke a token](/docs/api/personal-access-tokens#revoke-a-token). Revoking takes effect on the next request and never affects your other tokens or your signed-in connections.

## Next steps

- [Personal access tokens](/docs/api/personal-access-tokens): how tokens work and how to limit them.
- [Capabilities](/docs/api/capabilities): choose the right grants.
- [Supported tools](/docs/mcp/supported-tools): the capability each tool needs.
- [Connect to Tape MCP](/docs/mcp/connect): connect by signing in instead.
- [Security best practices](/docs/mcp/security): what a token can reach, and how to bound it.
- [Request limits](/docs/api/request-limits): the shared per-user budget.
