---
id: connect
title: Connect to Tape MCP
sidebar_label: Connect to Tape MCP
description: Add Tape to Claude, Claude Code, ChatGPT, Cursor, VS Code, Codex, Gemini Enterprise or any other MCP client, and sign in with your Tape account.
---

import ConnectMcpClientMp4 from '@site/static/docs/mcp/connect/connect-mcp-client.mp4';
import TapeMcpAddClientPng from '@site/static/docs/mcp/connect/tape-mcp-add-client.png';
import ConnectedClientRemovePng from '@site/static/docs/mcp/connect/connected-client-remove.png';
import ManageWhichClientsPng from '@site/static/docs/mcp/connect/manage-which-clients.png';
import MediaFrame from '@site/src/components/media-frame/media-frame.component';

Add Tape to your MCP client and sign in with your Tape account.

Every client connects to the same endpoint:

```
https://mcp.tapeapp.com/mcp
```

Add this URL to your client as a remote MCP server. Sign in to Tape when the client asks. You don't create or paste a token. The client opens Tape in your browser, you [approve the connection](#how-signing-in-works), and the client does the rest.

<MediaFrame caption="Add an MCP client shows the Tape MCP Server URL for your client.">
<video width="100%" controls muted preload="metadata" src={ConnectMcpClientMp4} aria-label="Tape MCP page in the settings window, where Add an MCP client opens the server URL https://mcp.tapeapp.com/mcp"></video>
</MediaFrame>

Pick your client below, follow its steps, then [check the result](#verify-the-connection). Prefer to give the client a [personal access token](/docs/mcp/connect-with-token)? Use a token for read-only access, for a server without a browser, or to limit the client to some of your workspaces.

## Claude

Use this in claude.ai, Claude Desktop and the Claude mobile apps. They share your connectors. Client documentation is in [Custom connectors using remote MCP](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

1. In Claude, open **Customize** → **Connectors**, select **+ Add**, then **Add custom connector**.
2. Enter `https://mcp.tapeapp.com/mcp` as the URL and select **Continue**.
3. Check the name, for example `Tape`. Under **Sign-in method**, keep **OAuth** and the options Claude detected. Select **Add**.
4. Select **Connect**, and approve the connection in Tape.

On Claude's Team and Enterprise plans, members can't add a custom connector themselves. An owner adds Tape for the whole organization under **Organization settings** → **Connectors**. They select **Add**, then **Custom** → **Web**, and enter the same URL. Members then select **Connect** under **Customize** → **Connectors** and sign in with their own Tape account.

To change a connector's settings later, remove it and add it again.

:::note Using Claude Desktop with a third-party model provider?
On these deployments, members can't add connectors themselves. The deployment's admin adds Tape as a managed MCP server with OAuth turned on ([sign-in for managed MCP servers](https://claude.com/docs/third-party/claude-desktop/mcp-sign-in)). Each member then connects it and approves the connection in Tape. If Claude refuses the sign-in on the way back, the admin adds `tapeapp.com` to that server's `oauth.additionalRedirectReferrerHosts`.
:::

## Claude Code {#claude-code}

Client documentation is in [Claude Code MCP](https://code.claude.com/docs/en/mcp).

1. Add the server:

   ```shell
   claude mcp add --transport http tape https://mcp.tapeapp.com/mcp
   ```

2. In Claude Code, run `/mcp`, select **tape** and choose **Authenticate**.
3. Approve the connection in the browser window that opens.

Options for `claude mcp add`:

- `--scope user` makes the server available in every project.
- `--scope project` writes it into the repository's `.mcp.json` so your team shares it. Each teammate signs in with their own Tape account.
- `--callback-port` is needed only if something on your machine requires a fixed port. Claude Code receives the sign-in on a random local port, and Tape accepts any port.

## ChatGPT

Client documentation is in [Add a custom MCP server](https://developers.openai.com/api/docs/guides/custom-mcp-server).

1. In ChatGPT on the web, go to **Plugins**, select the plus button, then **Add custom MCP server**.
2. Name it `Tape`. Under **Connection**, enter `https://mcp.tapeapp.com/mcp` as the **Server URL** and choose **OAuth** authentication.
3. Review the warning, select **I understand and want to continue**, then **Create as a plugin**.
4. Install the plugin, then sign in and approve the connection in Tape.

Your ChatGPT workspace permissions and security settings decide whether you can add and use custom MCP servers.

## Cursor (now Grok Build) {#cursor}

Cursor is now called Grok Build. The file `.cursor/mcp.json` works in both, and the card in Tape is still named **Cursor**. Client documentation is in [Grok Build MCP](https://docs.grok.com/build/agents-window/mcp).

1. Create `.cursor/mcp.json` in your project with the content below. To use Tape in every project, create `~/.cursor/mcp.json` instead.

   ```json title=".cursor/mcp.json"
   {
     "mcpServers": {
       "tape": {
         "url": "https://mcp.tapeapp.com/mcp"
       }
     }
   }
   ```

2. Save the file and restart Cursor or Grok Build.
3. Open **Customize** in the sidebar, find Tape, follow the sign-in prompt, and approve the connection in Tape.

## VS Code (GitHub Copilot) {#vs-code-github-copilot}

Client documentation is in [VS Code MCP servers](https://code.visualstudio.com/docs/agent-customization/mcp-servers).

1. Create `.mcp.json` at the root of your workspace with:

   ```json title=".mcp.json"
   {
     "mcpServers": {
       "tape": {
         "type": "http",
         "url": "https://mcp.tapeapp.com/mcp"
       }
     }
   }
   ```

   VS Code needs `"type": "http"`. The older `.vscode/mcp.json` with a `servers` key still works for now, but VS Code is [phasing that format out](https://code.visualstudio.com/docs/agents/reference/mcp-configuration).

2. Open the Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`), run **MCP: List Servers**, and start **tape**.
3. Allow VS Code to sign in when it asks, and approve the connection in Tape.

To use Tape in every workspace, run **MCP: Add Server** and choose **Copilot Global**. VS Code writes the entry to `~/.copilot/mcp-config.json`.

## Codex

Client documentation is in [Codex MCP](https://learn.chatgpt.com/docs/extend/mcp).

1. Add the server to `~/.codex/config.toml`, or to `.codex/config.toml` in a trusted project:

   ```toml title="~/.codex/config.toml"
   [mcp_servers.tape]
   url = "https://mcp.tapeapp.com/mcp"
   ```

2. Sign in:

   ```shell
   codex mcp login tape
   ```

3. Approve the connection in the browser window that opens.

## Gemini Enterprise {#gemini-enterprise}

Client documentation is in [Set up a custom MCP server](https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server).

Gemini Enterprise doesn't discover Tape's sign-in by itself. Someone in your Tape organization creates a [developer connection](/docs/api/oauth/clients#developer-connection) for it, and a Google admin enters its details in the Google Cloud console once. Gemini Business uses a client that Tape issues instead.

1. Get a client ID and secret.
   - **Gemini Enterprise in the Google Cloud console:** create a developer connection in Tape. Open **Settings** (select your organization name) or **Preferences** (select your profile picture), then select **Features** → **Developer** → **Developer connections** → **New connection**. Enter a **Connection name**, add the redirect URI `https://vertexaisearch.cloud.google.com/oauth-redirect`, and choose the **Capabilities**. Select **Create connection**. On the connection's page, under **OAuth connection**, select the eye button (**Show client secret**) next to **Client secret**, then **Copy and close**. Tape shows the secret only once. The page also shows the badge **Gemini Enterprise** and the URLs and client ID for Google's form.
   - **Gemini Business:** email [team@tapeapp.com](mailto:team@tapeapp.com) to request a client for your Tape organization. Gemini Business sends no PKCE, so it can't use a developer connection.
2. In your Gemini Enterprise app, open **Connected Data Stores** and create a *custom MCP server* data store with **OAuth 2.0** authentication:

   | Field             | Value                                       |
   | ----------------- | ------------------------------------------- |
   | MCP Server URL    | `https://mcp.tapeapp.com/mcp`               |
   | Authorization URL | `https://api.tapeapp.com/oauth/authorize`   |
   | Token URL         | `https://api.tapeapp.com/oauth/token`       |
   | Client ID         | The client ID from step 1                   |
   | Client Secret     | The client secret from step 1               |
   | Scopes            | See below                                   |

   In the Google Cloud console, also select **Enable PKCE Support**. Every developer connection requires PKCE, so without it, connecting fails.

3. Wait until the data store's state is **Active**. A data store created outside the app can't be linked to it later.
4. The admin, then each user, authorizes the connector once in the Gemini Enterprise web app and approves the connection in Tape.
5. Only then, in the Google Cloud console, open the data store and select **Actions** → **Reload custom actions**. Select the Tape tools and select **Enable actions**. No action is enabled by default.

Gemini Enterprise and Gemini Business can't ask for more scopes later, so *the scopes you enter are all it ever gets*. Through a developer connection, Tape also limits them to the connection's capabilities, and an empty **Scopes** field gives Gemini Enterprise every capability of the connection. Through the client Tape issues for Gemini Business, an empty field lets the connector only read apps and records, so fill it in. To name the scopes for the full set of Tape MCP tools, enter them on one line, separated by single spaces:

```text
organization:read workspaces:read workspaces:edit apps:read apps:edit records:read records:edit records.comments:read records.comments:edit automations:read automations:edit automations:run
```

Leave out `automations:run` if the connector shouldn't run automations on request. Changes to records still trigger automations. For a read-only connector:

```text
organization:read workspaces:read apps:read records:read records.comments:read automations:read
```

Keep these points in mind:

- **A developer connection's capabilities are a ceiling.** Tape narrows the scopes Gemini Enterprise asks for to the connection's **Capabilities**. A tool that needs a capability outside them fails with an error that names it, and no approval can add it. The connection's creator, or an owner or admin of your organization, can add it on the connection's page. A capability added there reaches only users who authorize again, and only if the **Scopes** field in Gemini Enterprise is empty or includes it. A capability removed stops working at once for everyone connected.
- **One Tape organization per connection.** Only members of the organization that created the developer connection can connect it. For several Tape organizations, create a developer connection, and in Google a data store, in each one.
- **Who manages a developer connection.** Every member can create one. Guests can't. Its creator manages it, and owners and admins of your organization see and manage every developer connection. Deleting one disconnects everyone who connected it. **Refresh client secret** ends the old secret at once, so Gemini Enterprise stops working until you paste the new secret into its connector.
- **Where admins control it.** A connector through a developer connection shows under **Settings** → **Features** → **Connections**, not under **Tape MCP**, and follows the policy set there. If your organization allows only approved connections, an owner or admin connects it once first.
- **Google Cloud console prerequisites.** The admin needs Google's Discovery Engine Editor role. The organization policy must allow custom MCP data stores, and the egress hosts `mcp.tapeapp.com` and `api.tapeapp.com` must be allowed. Users need Google Identity (Google Workspace or Cloud Identity) or workforce identity federation. See Google's guide.
- **Gemini Business** can't edit a connector's OAuth settings afterwards. To change them, delete the connector and create it again.
- **How long a connection lasts.** Through a developer connection, each user signs in again one year after approving it, as with other clients. Through the client Tape issued for Gemini Business (not a developer connection), there's no yearly reconnect, as long as Gemini Business uses the connection at least once every 90 days.

## Other MCP clients

Any client that supports *remote MCP servers with OAuth* can connect. Add a Streamable HTTP server with Tape's URL, and complete the sign-in when the client asks:

```json
{
  "mcpServers": {
    "tape": {
      "url": "https://mcp.tapeapp.com/mcp"
    }
  }
}
```

Tape has no SSE endpoint. Wherever a client offers a transport, choose Streamable HTTP or plain "HTTP".

Tape shows the same setup in its settings. Open **Settings** (select your organization name) or **Preferences** (select your profile picture), then select **Features** → **Tape MCP**. The page opens on **Discover MCP clients**. **Connected** appears once you've connected a client, and owners and admins also see **Manage**.

- **Add an MCP client** opens the **Connect an MCP client** dialog. It shows the **MCP server URL** and a **JSON configuration** for the connection type you choose.
- **Streamable HTTP** is the recommended connection type. **STDIO (via mcp-remote)** is for clients that don't support remote HTTP connections.
- The **Discover MCP clients** tab has a card for ChatGPT, Claude, Cursor, Gemini Enterprise and Visual Studio Code. Select **Get started** on yours.

Guests don't see the **Features** group in the settings.

<MediaFrame caption="The Discover MCP clients tab lists clients you can connect. Add an MCP client is at the top."><img src={TapeMcpAddClientPng} alt="Discover MCP clients tab with a card for each client." /></MediaFrame>

**Clients that only run local servers** reach Tape through the [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) bridge. This includes Claude Desktop's `claude_desktop_config.json`. The bridge runs on your computer, opens the sign-in in your browser, and needs Node.js.

```json
{
  "mcpServers": {
    "tape": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.tapeapp.com/mcp"]
    }
  }
}
```

If the client can't sign in to remote servers either way, connect it with a token.

To test the endpoint by hand, point the [MCP Inspector](https://github.com/modelcontextprotocol/inspector) at `https://mcp.tapeapp.com/mcp` and use its OAuth flow.

Building your own client? See [Build an MCP client](/docs/mcp/build-a-client).

## Check the result {#verify-the-connection}

1. **Ask the assistant which Tape tools it has.** A populated tool list shows that the client reaches the server.
2. **Ask it which Tape account it's connected as**, for example "Which Tape user and organization are you connected as?" The answer names your user and your organization.

The second step uses `tape-fetch` with `type: "self"`. It needs no capability and also lists which tools the connection can use. Listing the tools needs no sign-in, so the list can appear even when the sign-in failed. If the tool list appears and this step fails, the problem is the sign-in, not the connection. `tape-get-users` is a different tool. It finds *other* people by name.

From the shell, the health endpoint answers without any client:

```shell
curl https://mcp.tapeapp.com/health
```

```json title="Response"
{ "status": "ok" }
```

## How signing in works

1. **Your client contacts the Tape MCP Server** and gets a `401` that points to Tape's sign-in. It finds the rest by itself. You only give it the server URL.
2. **Your browser opens Tape.** Sign in if you aren't signed in yet. If you belong to more than one *organization*, choose the one to connect. The connection reaches only that one. For another organization, connect again, in most clients by adding Tape a second time under another name.
3. **Review the connection.** The screen reads **Connect with Tape MCP**. It says that the client respects your Tape permissions, acts on your behalf, and can:
   - View your organization and its members
   - Run your automations, which can send emails and call other services

   This short list stands for every capability the Tape MCP tools use. A client that asks for a different set sees one line for each capability instead. Gemini Enterprise connectors get this longer screen in every case, titled **Connect with Tape**.

   Tape marks a client **Unverified** when it can't tie the client to a website, typically a self-registered client on your own computer, and every developer connection. The screen doesn't show where your browser returns to. Continue only if you started the connection yourself from the client.
4. **Select Continue.** Your browser returns to the client, and the Tape tools are ready to use.

The connection acts *as you*. It reaches only what you can reach in Tape, and everything it changes shows you as the author. One sign-in covers every capability the [Tape MCP tools](/docs/mcp/supported-tools) use. None of them manages members, shares records, manages webhooks or sends email. For a narrower connection, use a token.

**Who can connect.** Every member of a Tape organization can connect a client. Guests can't. Owners and admins of an organization can also [limit which clients members may connect](#for-organization-admins). If your organization does, the sign-in screen tells you why it can't continue.

**How long it lasts.** Your client renews its access in the background. A connection ends after 90 days unused, and one year after you approved it. The client then asks you to sign in again. Connections through the client Tape issues for [Gemini Business](#gemini-enterprise) have no one-year limit.

Each client and each device gets its own connection, so connecting a second laptop doesn't disconnect the first. You can hold up to 10 connections to the same client. An eleventh ends the oldest.

**What else ends a connection.** Tape ends your connections when you become a guest in the organization, or when your account is deactivated. When you go from owner or admin to member, Tape ends your connections to clients restricted to owners and admins. Getting your role back, or being reactivated, doesn't restore them. Sign in again from the client. Changing your password ends none of them.

## Manage your connections

**In Tape**, open **Settings** (select your organization name) or **Preferences** (select your profile picture), then select **Features** → **Tape MCP** → **Connected**. The list shows each MCP client you connected. Select **Manage** on a row to see when you first connected it and when it was last used. Tape lists clients by app, so **Claude** covers claude.ai, Claude Desktop and Claude Code.

**Last used** changes when a tool call of the client reaches Tape. Connecting alone doesn't count, and new activity can take up to an hour to show.

To disconnect a client on every device, select **Manage** on its row, then **Remove**. It stops working on its next request.

<MediaFrame caption="Select a connected client to see when you first connected it and last used it. You can remove it there."><img src={ConnectedClientRemovePng} alt="Connected tab with the details of Claude and the Remove button." /></MediaFrame>

**In the client**, removing the server or connector deletes the client's copy of your sign-in. Most clients don't tell Tape, so the connection stays listed in Tape until it expires after 90 days unused. Remove it in Tape as well to end it right away.

### For organization admins

Owners and admins manage clients for the whole organization under **Tape MCP** → **Manage**. Other members don't see this tab. On it you find:

- **All MCP clients** lists every client that is connected to or approved for your organization. The **Access** column shows how many members connected a client, or **Not connected**. For a client limited to owners and admins, **Restricted** stands in front of it.
- **Approved MCP clients** lists the clients members may connect. It appears only while **Approved MCP clients only** is chosen.
- **Disconnect all connections to Tape MCP** disconnects everyone at once with **Disconnect all users**. Everyone then signs in again to reconnect.

**Which clients members can connect** offers **All MCP clients** or **Approved MCP clients only**.

<MediaFrame caption="Choose All MCP clients or Approved MCP clients only."><img src={ManageWhichClientsPng} alt="Manage tab with the setting Which clients members can connect open." /></MediaFrame>

- Switching to **Approved MCP clients only** disconnects no one. Tape approves every MCP client that someone in your organization is connected to at that moment. Review the **Approved MCP clients** list afterwards, and remove or restrict what you don't want.
- Removing a client from that list disconnects everyone from it, owners and admins included.
- From then on, members can connect approved clients only.
- Owners and admins can connect any client. When only approved clients are allowed, connecting a client approves it for the organization.
- Limiting clients requires the Premium or Enterprise plan. On other plans, the setting is locked. If your organization moves to a plan without it, members can connect any client again.

**In the ⋯ menu of a client's row:**

- **Access** → **Owners and admins** takes a client away from members. The table then shows it as **Restricted**. Members' connections to it end immediately, and setting **Access** back to **Everyone** doesn't restore them.
- **View members** shows who connected a client, and lets you disconnect one of them.
- **Disconnect all members** disconnects everyone from one client, owners and admins included.
- **Remove MCP client** removes the client from the approved clients and disconnects everyone from it. It's only in the **Approved MCP clients** list.

These controls apply to signed-in clients. They don't cover [personal access tokens](/docs/mcp/connect-with-token), so a member can still connect a client with a token.

## Troubleshooting

**The browser says Tape doesn't know the client registration.**
Tape removes a self-registered client if no one connects it within 25 hours. Remove Tape from the client and add it again.

- For `mcp-remote`, also delete its stored registrations with `rm -rf ~/.mcp-auth`.
- In VS Code, run **Authentication: Remove Dynamic Authentication Providers**, select Tape, and connect again.
- For Gemini Enterprise, the message means the client ID is wrong or the developer connection was deleted. Compare it with the **Client ID** on the connection's page. A deleted developer connection can't be brought back, so create a new one. For Gemini Business, ask Tape for a new client.

**The sign-in page says "This request has expired".**
Complete a sign-in soon after you start it, in the browser where the sign-in page first opened. The page also shows this message when the request was already answered. That happens after you went back in the browser, or opened its address in another browser. Start the connection again from your client and complete it in one browser.

**The sign-in page doesn't let you continue.**
It names the reason. Guests can't connect clients, your organization allows only approved clients, or it limits this client to owners and admins. Ask an owner or admin of your organization. If the page says that the connection belongs to another organization, switch to an account of that organization.

**The sign-in page says the connection couldn't be completed, with reason `AUTHORIZE_SCOPE_UNKNOWN`.**
A scope is misspelled or contains an invisible character. This happens when you type scopes by hand, as in Gemini Enterprise. Recreate the connector with the one-line list under [Gemini Enterprise](#gemini-enterprise).

**Gemini Enterprise fails at sign-in with reason `AUTHORIZE_PKCE_INVALID`.**
The connector sends no PKCE. In the Google Cloud console, select **Enable PKCE Support** for the connector. Gemini Business can't send PKCE, so it uses [a client Tape issues](#gemini-enterprise).

**A tool fails saying the connection doesn't have a capability.**
The [developer connection](/docs/api/oauth/clients#developer-connection) lacks it. Add the capability on the connection's page in Tape first, then authorize the client again. Authorizing again without that step doesn't add it.

**The client keeps asking you to approve more access.**
A connection with fewer capabilities asks again the first time a tool needs one it lacks. Tape answers that call with `403` and `insufficient_scope`, and names the missing capability. Approve it, and the client continues with a new connection that includes it. Nothing ran, so the client can safely send the call again.

**It worked, and now Tape refuses every call with `401`.**
The connection has ended. You or an admin removed it in Tape, it expired, or your role changed. The response says `The access token is not active.` Sign in again from the client.

**Calls fail with `503` and a `Retry-After` header.**
Tape couldn't check the connection at that moment. Wait a few seconds and retry. Your connection is unaffected.

**The client shows the server as failed, or reports a `404` or `405` error.**
The URL probably lacks the `/mcp` path (`https://mcp.tapeapp.com/` answers `404`), or the client is configured for SSE (`GET /mcp` answers `405`). Tape serves JSON-RPC over `POST` at `https://mcp.tapeapp.com/mcp`. Opening that URL in a browser returns `405` by design.

**Every call fails with `403 Forbidden`.**
A proxy or gateway in front of Tape changed the `Host` header. Configure it to forward `Host: mcp.tapeapp.com`.

**A tool fails with a permission error that names no capability.**
Then the connection's capabilities aren't the cause. Your own access applies, and a connection never grants access you don't have. The error says that your access to the record or app isn't enough, or names the role you need. Some actions require a role. Creating a workspace requires an organization role that permits it, and changing a workspace requires the **Admin** role in the workspace.

**Reading a workspace returns no apps.**
Reading a workspace also returns its apps, which need `apps:read` on top of `workspaces:read`. Without it, you get the workspace back with `apps: null` and a reason, not an error. That `null` means Tape *didn't read the apps at all*, unlike `[]` (none you can see). Never report such a workspace as empty.

**A tool answers "not found" for something you know exists.**
Check the ID and the `type` you sent. With a token, also check its [content access](/docs/mcp/connect-with-token#troubleshooting-a-token-connection). Every automation route requires the **Admin** role in the app's workspace. Without it, reading or changing one automation or run answers "not found". So does `tape-get-runs` filtered by a workspace, app or automation. The listings return an empty page instead. A record or app you can't reach may also be refused with a permission error. For a workspace, the error names the role or membership you need.

**Tools fail with "Tape API rate limit exceeded".**
Through MCP, a limited call is a tool error, not an HTTP `429`. It says how many seconds to wait. Wait that long, then retry. All your connections and tokens share one per-user Developer API budget. A busy assistant competes with your other integrations that use your tokens. Using Tape in the browser doesn't count against it. See [Rate limits](/docs/mcp/rate-limits).

**Tape rejects large tool arguments with `413`.**
Request bodies are capped at 128 KB. Split the work across several calls.

## FAQ

**Which plan do I need?**
The Tape MCP Server is available on every plan. Limiting which clients members may connect requires the Premium or Enterprise plan. In Tape, reports, record layouts and rules are part of these two plans. See [Pricing](https://get.tapeapp.com/pricing/). Your AI assistant's own plan or admin must also allow custom connectors.

**Can I connect without signing in through a browser?**
Yes. Connect with a personal access token. A token is also the way to give your AI assistant read-only access, or access to only some of your workspaces and apps.

**Can the Tape MCP Server delete anything?**
Only blocks. `tape-update-blocks` (beta) deletes blocks of dashboards, forms and record layouts. Its `restore` command brings a block back with the `block_id` and `position` the delete returned. Blocks that couldn't be restored, such as callouts, can't be deleted. No tool removes a record, comment, app, workspace, automation, field, field option, view or record layout, and none is planned. A person removes them in the Tape app. A write can still overwrite. `tape-update-app` replaces a field entry's top level instead of patching it, so Tape flags it as destructive even though it deletes no field.

This limit applies to the *tools*, not to the *credential*. Most `:edit` capabilities permit deletion through any *other* client or script that uses the credential:

- `records:edit` covers deleting records.
- `apps:edit` covers deleting apps, fields and views.
- `records.comments:edit` covers deleting your own comments.
- `automations:edit` covers deleting automations.
- `workspaces:edit` covers deleting a workspace and everything inside it.

The access token a client receives when you sign in is also valid at the Tape Developer API.

**How do I attach a file?**
In two steps. `tape-create-file-upload` creates a short-lived upload URL, then the client POSTs the file to it directly. The bytes never travel through the MCP server. The handle you get back goes into an attachment or image field like any other value. A client that can't make HTTP requests of its own can't perform the second step. Add the file in the Tape web interface instead.

**Do changes through the Tape MCP Server trigger automations and webhooks?**
Yes, by default. A record or comment written through MCP behaves like one written by hand. It notifies followers, fires webhooks, and triggers automations, which can send email and make outbound HTTP calls. `tape-create-records`, `tape-update-record` and `tape-create-comment` accept `silent`, `no_webhook` and `no_workflow` to suppress each of these. All three default to `false`. Changes to apps and blocks fire the [`app.update` webhook](/docs/api/resource/webhook) of the app, and their tools have no such switches. See [Security best practices](/docs/mcp/security).

## Next steps

- [Connect with a token](/docs/mcp/connect-with-token): connect with narrower access through a personal access token.
- [Supported tools](/docs/mcp/supported-tools): what each tool does and which capability it needs.
- [Security best practices](/docs/mcp/security): what a connection can reach, and how to limit it.
- [Capabilities](/docs/api/capabilities): how capabilities limit a connection.
- [Request limits](/docs/api/request-limits): the shared per-user budget.
- [Build an MCP client](/docs/mcp/build-a-client): build your own client.
- In the Help Center: [Set up Tape MCP](https://help.tapeapp.com/en/articles/18449282-set-up-tape-mcp)
