# Security best practices

> How to connect an MCP client to Tape safely, choose between signing in and a token, contain prompt injection and disconnect.

Use this page to connect an MCP client to Tape safely and to limit what a client can do as you.

## Connect only clients you trust

There is one official endpoint:

```text
https://mcp.tapeapp.com/mcp
```

Anything else that claims to be the Tape MCP Server is not. Connect only a client you trust with your data, because it reaches everything its credential reaches. It may send what it reads to the model provider it runs on, or to other systems it's connected to.

When you sign in, the consent screen names the client that is asking. A client Tape hasn't verified is marked **Unverified**. Its name is self-asserted, so approve only a connection you started yourself.

Organization owners and admins can see and disconnect the clients of every member who signed in. On the Premium and Enterprise plans, they can also allow **Approved MCP clients only**. These controls don't cover personal access tokens. See [For organization admins](https://developers.tapeapp.com/docs/mcp/connect#for-organization-admins).

## How the server handles your credential

The server itself holds *no credential that can read or change your data*. Every call that touches your data uses the credential your client sent, for that one request only. That's the access token from signing in, or a personal access token. The credential is the boundary, so choosing and scoping it is the main control you have.

-   **Only the `Authorization` header counts.** The server never sees your browser session. Cookies don't reach it, and the endpoint sends no CORS headers, so a web page you visit can't call it as you.
-   **A sign-in token is checked on every request.** Nothing is cached. A connection you remove stops working on its next request.
-   **A personal access token goes straight to the Developer API**, which checks it on every tool call.
-   **The server answers only requests addressed to `mcp.tapeapp.com`.** This blocks DNS rebinding, where a malicious page points another host name at the server.

## Choose how much the assistant can reach

**Signing in is broad by design.** A [signed-in connection](https://developers.tapeapp.com/docs/mcp/connect#how-signing-in-works) reaches every workspace and app you can reach. Clients ask for every capability the Tape MCP tools use, including editing apps and workspaces, and editing and running automations.

None of those capabilities manages organization or workspace members, shares records, manages webhooks, or sends email. Tape doesn't stop a client from asking for more, though. When a client asks for exactly the set the Tape MCP tools use, the consent screen usually shows a short summary that doesn't name each capability. Otherwise it shows one line for each capability, so read it before you approve.

The access token a client receives when you sign in also works at the Tape Developer API. The client, or the platform it runs on, can use every capability you approved directly. That includes the deletions the `:edit` capabilities allow. If you wouldn't trust a client with that, connect it with a narrower personal access token instead.

**A token can be narrower.** When the assistant should only read, or reach only some of your data, connect it with a [personal access token](https://developers.tapeapp.com/docs/mcp/connect-with-token). Both of a token's grants only subtract:

-   **[Capabilities](https://developers.tapeapp.com/docs/api/capabilities).** A token with only `apps:read` and `records:read` gives you an assistant that answers questions and can't change anything. Start there, and add write capabilities only when you want the assistant to write.
-   **Content access.** Limit the token to the workspaces and apps the assistant needs, instead of all of them.

Beyond that:

-   **Use one token per client.** You can't revoke a shared token without breaking something unrelated, and you can't tell which client did what.
-   **Never commit a token.** Prefer the environment-variable form for your client. See [Connect with a token](https://developers.tapeapp.com/docs/mcp/connect-with-token#before-you-start).

Whichever way you connect:

-   **The assistant never exceeds your access, except through automations.** Its access is your own permissions, narrowed by its capabilities. The two automation write capabilities escape that, because an automation runs with its *own* access. `automations:run` can start one that reaches apps outside a token's content access. `automations:edit` can rewrite a live automation's actions and let its own trigger fire them. See the [`automations:run` callout](https://developers.tapeapp.com/docs/mcp/connect-with-token#automations-run-as-their-owner).
-   **Tape attributes everything the assistant does to you.** Records the assistant creates or changes show you as the author in the activity stream. To tell an assistant's activity apart, connect it from a dedicated user account.

## Guard against prompt injection

Tape records hold content other people wrote, such as field values, comments, file names and imported data. When an assistant reads that content, it enters the model's context. Someone can craft text there to read as instructions instead of data.

> An injected instruction acts with your credential
> 
> A successful injection doesn't need to break Tape's permissions to do damage. It acts entirely inside them. It could exfiltrate data the assistant can read by writing it somewhere the attacker can see, or change records the credential may change.

To limit the damage:

-   **Treat tool results as untrusted input**, not as instructions, the same way you treat any content from an external system.
-   **Review write actions before you approve them.** If your client can gate write tools behind a confirmation, configure it that way. Every tool carries the standard MCP annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`). A client can tell the read-only tools from the ones that write, and single out the ones flagged destructive. `tape-run-automation` is the only tool flagged `openWorldHint`, because it runs an automation on request. Give it its own confirmation step. See [Tool annotations](https://developers.tapeapp.com/docs/mcp/supported-tools#tool-annotations).
-   **Treat a file upload URL as a secret.** `tape-create-file-upload` returns an `upload_url` that needs no authentication. It accepts one upload until it's used or expires. A client should not log it or write it into a record.
-   **Prefer a read-only token** for anything exploratory. A token without write capabilities can't be turned against your data, whatever it reads. When you sign in, most clients ask for write capabilities too, and you can't narrow that when you approve. For read-only use, connect with a token, or in Gemini Enterprise enter the [read-only scopes](https://developers.tapeapp.com/docs/mcp/connect#gemini-enterprise).
-   **Choose which apps the assistant can see.** Content access limits a credential, but it doesn't isolate data. Treat it as a way to reduce the blast radius, not as a boundary around sensitive information. See [the caveat on content access](https://developers.tapeapp.com/docs/api/personal-access-tokens#content-selection).

**Writes reach beyond the record they touch.** By default, a record or comment written through MCP behaves like one written by hand. It notifies followers, fires webhooks, and triggers [automations](https://developers.tapeapp.com/docs/automations/introduction). An automation can send email and make outbound HTTP calls, so a single injected write can turn into egress out of Tape. `tape-create-records`, `tape-update-record` and `tape-create-comment` accept `silent`, `no_webhook` and `no_workflow` to suppress each of those. All three default to `false`, so the safe behavior is opt-in. Changes to apps and blocks fire the [`app.update` webhook](https://developers.tapeapp.com/docs/api/resource/webhook) of the app, and their tools have no such switches.

**The Tape MCP Server can also write automations.** Dedicated tools list, create, change and trigger them, and `tape-fetch` reads a definition and a single run. So an injected instruction doesn't have to hope a write fires a trigger. It can compose the trigger itself, or start an existing automation whose actions send email and call external systems.

Two properties bound this:

-   A created automation starts *paused* and needs a deliberate second call to activate.
-   Tape refuses to activate an invalid definition, even though its `broken` flag reads `false`. An empty action list is valid.

Neither helps against an automation that is already live. Treat `automations:edit` and [`automations:run`](https://developers.tapeapp.com/docs/mcp/connect-with-token#automations-run-as-their-owner) as write capabilities of a heavier class than `records:edit`.

## The access guard

Some changes widen who can see or add data. Through MCP, Tape refuses them, and nothing of the call is applied. The Tape MCP Server sends this guard, `reject_access_widening`, on every write of an app or its blocks, and when it creates a record layout. No tool can turn it off. Tape refuses:

-   **A report that counts records its viewers can't see.** Creating or restoring a report with `ignore_record_permissions`, setting it, or keeping it while the report's data changes. A new title or a move passes.
-   **Deleting such a report**, or a block that holds one, because its restore would be refused too.
-   **Giving form submitters access.** A form created through MCP gives submitters no access to the record they submitted, and `submission_access_level` is refused.
-   **Changing a form's data source.** Everyone who can open a form can create records in its data source, so `tape-create-app` sets it once and nothing changes it afterwards.
-   **Deleting a callout**, or a block that holds one, because it couldn't be restored.

For reports and callouts, the refusal reads `Error: the Tape API rejected the request` with `dev_api_access_widening_rejected`, names the refused part, and says that a person makes the change in Tape. No tool has an argument to set `submission_access_level` or to change the data source of an existing form, so the tool refuses such a call itself with `Input validation error` and names the setting. The tools' side of it is described under [Access-widening guard](https://developers.tapeapp.com/docs/mcp/tools-blocks-reference#access-widening-guard).

> The guard bounds the assistant, not the credential
> 
> The guard catches an assistant's mistake or an injected instruction. It isn't a permission. Whoever holds the credential can send the same change to the Developer API without the guard.

## Scopes per tool

Each tool needs the [capabilities](https://developers.tapeapp.com/docs/api/capabilities) of the API routes it calls, and Tape checks them on every call. [Supported tools](https://developers.tapeapp.com/docs/mcp/supported-tools#at-a-glance) lists them per tool. Some tools need two, because they read before they write. `tape-search` accepts either `apps:read` or `records:read` and returns only what the credential may read. To see which tools a credential can use, ask the assistant to call `tape-fetch` with `type: "self"`. Its `current_tool_access` marks each tool `available`, `partial` or `unavailable`, with the capabilities to add.

## Tokens limited to some content

A personal access token can be limited to selected workspaces and apps:

-   **Outside the selection, Tape answers "not found",** the same as for an ID that doesn't exist. Through MCP, the error says the item is not found or outside the token's content selection.
-   **Listings and searches return fewer results** instead of an error. Some calls refuse instead, for example `tape-get-apps` with a `workspace_id` outside the selection.
-   **Writes that point at another app are checked too,** for example a report's source app or a form's data source.
-   **Creating a workspace needs content access All.**
-   **Automations escape the selection.** A run executes with the automation's own access, whatever the token that started it.

## What the tools can't do

Some limits are structural. They hold whatever the credential allows:

-   **Nothing deletes, except blocks.** There is no tool to delete a record, comment, app, workspace, automation, field, field option, view or record layout. Removing them is a human action in the Tape app. For fields, see [Change a database](https://developers.tapeapp.com/docs/mcp/tools-databases-reference#change-a-database). `tape-update-blocks` (beta) deletes blocks of dashboards, forms and record layouts. It refuses to delete a block it couldn't restore. See [Change blocks](https://developers.tapeapp.com/docs/mcp/tools-blocks-reference#change-blocks).
-   **No tool manages access.** The Tape MCP Server can't add or remove workspace members, share a record, change permission settings, or assign or pin a record layout. The [access guard](#the-access-guard) also refuses reports and forms that would widen access. Writing data can still change who sees a record. If an app has a [record-level access rule](https://help.tapeapp.com/en/articles/18449221-control-access-per-record) on a user field, adding a person to that field gives them access to the record, and removing them takes that access away, as it does in Tape. An automation that fills the field does the same. Without such a rule, assigning a person changes no access, and an @mention never does. A new workspace of the type `open` gives every member of the organization full access.
-   **No arbitrary HTTP, and no file downloads.** There is no proxy tool an injected instruction could point at a URL of its choosing.

These limits are deliberate. When a client connects, the server also tells the model that it can't delete anything but blocks.

> The limits bound the tools, not the credential
> 
> Most `:edit` capabilities go beyond these limits through any *other* client or script that uses the credential:
> 
> -   `records:edit` permits deleting records.
> -   `apps:edit` permits deleting apps, fields, and views.
> -   `records.comments:edit` permits deleting your own comments.
> -   `automations:edit` permits deleting automations.
> -   `workspaces:edit` permits deleting a workspace and everything inside it.
> 
> So "it can't delete anything but blocks" is true of the tool list and false of the credential. Grant accordingly.

## Disconnect when in doubt

Disconnecting is the kill switch, and it's cheap. It takes effect on the *next request*. Nothing is cached, and nothing needs re-issuing.

-   **A signed-in client.** Disconnect it in Tape. See [Manage your connections](https://developers.tapeapp.com/docs/mcp/connect#manage-your-connections). Organization admins can disconnect a client for one member or for everyone.
-   **A token.** Open **Settings** (select your organization name) or **Preferences** (select your profile picture), then select **Features** → **Developer**, and revoke the token there.
-   Removing a client in Tape's settings ends every connection you have to that client. claude.ai, Claude Desktop and Claude Code, for example, are all the one client **Claude**. Removing a client or revoking a token never affects your other clients, tokens or account.
-   If a token may have leaked, revoke it first and investigate afterwards. Every personal access token starts with `tape_pat_`, so you can add this prefix to your secret scanner to spot a leaked token.
-   Disconnect a client when you stop using it. Don't leave a live connection, or a token in a config file you've forgotten about.

## Next steps

[

Connect to Tape MCP

sign in from your client and manage your connections.

](https://developers.tapeapp.com/docs/mcp/connect)[

Connect with a token

set up a read-only or narrower connection.

](https://developers.tapeapp.com/docs/mcp/connect-with-token)[

Capabilities

choose the fewest grants that work.

](https://developers.tapeapp.com/docs/api/capabilities)[

Personal access tokens

how content access works.

](https://developers.tapeapp.com/docs/api/personal-access-tokens)[

Supported tools

check which tools write, and which are flagged destructive.

](https://developers.tapeapp.com/docs/mcp/supported-tools)
