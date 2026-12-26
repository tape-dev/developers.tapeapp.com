# Tape MCP Server

> Connect an MCP client to Tape, so your AI assistant can search, read and change your records and apps, and build dashboards, forms and record layouts.

Use the Tape MCP Server to search, read and change your Tape data from your AI assistant. It also builds dashboards, forms and record layouts for you (beta).

The **Model Context Protocol (MCP)** is an open standard that connects AI applications to external systems. Point an MCP client at the Tape MCP Server and sign in with your Tape account. Your AI assistant then works with your Tape data directly, and you stop copying content back and forth.

|  |  |
| --- | --- |
| **Endpoint** | `https://mcp.tapeapp.com/mcp` |
| **Transport** | Streamable HTTP, JSON-RPC 2.0 over HTTP `POST` |
| **Authentication** | Sign in with your Tape account (OAuth 2.1), or a personal access token |
| **Tools** | See [Supported tools](https://developers.tapeapp.com/docs/mcp/supported-tools) |
| **Resources** | See [Resources](#resources) |
| **Health check** | `https://mcp.tapeapp.com/health` |

> Which way should I connect?
> 
> Using Claude, Claude Code, ChatGPT, Cursor (now Grok Build), VS Code or another client that can sign in? [Sign in with your Tape account](https://developers.tapeapp.com/docs/mcp/connect), no token needed. Want read-only access, only some workspaces, or a client without a browser? [Connect with a personal access token](https://developers.tapeapp.com/docs/mcp/connect-with-token). [Authentication](#authentication) compares both.

## What you can do

With the Tape MCP Server connected, you can ask your AI assistant to:

-   **Search** across your apps and records, and follow references between them.
-   **Take stock** of what reaches you outside the apps you can browse, such as the records shared with you individually. No app-based listing returns those.
-   **Read** records, field values, apps, views, workspaces, and users, including the exact field structure of an app.
-   **Create and update** records, post comments, and create file upload URLs.
-   **Build structure** by creating and updating workspaces, database apps, fields, and views.
-   **Build dashboards, forms and record layouts (beta)** by creating dashboards with reports, forms that create records, and record layouts, and by changing their blocks. See [Build dashboards, forms and record layouts](https://developers.tapeapp.com/docs/mcp/tools-blocks).
-   **Work with automations.** Read their definitions and run history, create and change them, and trigger one manually, which runs it with the automation's own access.

Two things are absent by design:

-   **No tool deletes anything but blocks.** Not a record, comment, app, workspace, automation, field, field option, view or record layout. `tape-update-blocks` deletes blocks of dashboards, forms and record layouts. Its `restore` command brings a block back with the `block_id` and `position` the delete returned. Blocks that couldn't be restored, such as callouts, can't be deleted.
-   **No tool manages access.** The Tape MCP Server can't add or remove workspace members, share a record, change permission settings, or assign a record layout to people. If an app has a [record-level access rule](https://help.tapeapp.com/en/articles/18449221-control-access-per-record) on a user field, adding a person to that field gives them access to the record, and removing them takes that access away, as it does in Tape. A new workspace of the type `open` gives every member of the organization full access.

> A write can still lose data
> 
> `tape-update-app` replaces a field entry's top level instead of patching it. Flags you leave out, such as `required`, reset to `false`. That's why it stays flagged destructive, even though it deletes no field and no option.

Workspace reads are *membership-scoped*. They return the workspaces *you* belong to, not an inventory of your organization's workspaces.

Your MCP client lists every tool when it connects. To see which ones your credential can use, [check the connection](https://developers.tapeapp.com/docs/mcp/connect-with-token#check-the-result). Each tool also carries standard hints that tell a client whether it only reads, can overwrite data, or reaches outside Tape. See [Tool annotations](https://developers.tapeapp.com/docs/mcp/supported-tools#tool-annotations).

When a client connects, the server also sends instructions for the model. They state the rules no single tool can state for the others. Nothing done through these tools can be undone from MCP, except deleting a block. Tape's trash is only open to people in the Tape app. An update replaces what it touches, and a write to a list field, such as assignees or categories, replaces the whole list. `tape-run-automation` is the only tool that runs an automation on request. Changes to records, comments and apps still fire webhooks and automations, as the same change in Tape does. They end with advice for the model. It should read before it overwrites, prefer creating over replacing, and ask the person when a call is ambiguous.

## How it works

The MCP server is a thin adapter in front of the public [developer API](https://developers.tapeapp.com/docs/api/introduction). It holds no data and no credential that can read or change your data. Every call that reads or changes your data uses *your* credential, either the one your client received when you signed in or the token you configured.

```text
MCP client  ──HTTPS──▶  mcp.tapeapp.com  ──▶  Tape Developer API  ──▶  Tape
(Claude Code,            (tool calls)          (api.tapeapp.com)
 Cursor, VS Code, …)
```

The credential is yours, so the Tape MCP Server reaches only what you can reach. Its capabilities narrow that further, and for a token, so does its content access.

The *automation* capabilities are the exception. An automation runs with its own access, not with your credential's. So [`automations:run`](https://developers.tapeapp.com/docs/mcp/connect-with-token#automations-run-as-their-owner) can start one that reaches further than the credential, and `automations:edit` can rewrite what a live automation does before its own trigger fires it.

## Resources

Besides tools, MCP defines *resources*. They're reference documents a client reads directly, without spending a tool call on them. Tape serves its reference specifications this way:

-   how each [field type](https://developers.tapeapp.com/docs/api/resource/field-value/overview) expects a value to be shaped when you write it
-   how to define a field
-   how to write a record filter
-   how a view is configured
-   the grammar of an automation definition
-   the block grammar of dashboards, forms and record layouts (beta)
-   what each kind of `tape-fetch` result looks like

| Resource | URI |
| --- | --- |
| Field values, the whole specification | `tape://docs/field-value-spec` |
| Field values, one field type | `tape://docs/field-value-spec/{field_type}` |
| App fields, the whole specification | `tape://docs/app-field-spec` |
| App fields, one field type | `tape://docs/app-field-spec/{field_type}` |
| Record filters, the whole specification | `tape://docs/filter-spec` |
| Record filters, one field type | `tape://docs/filter-spec/{field_type}` |
| Views, the whole specification | `tape://docs/view-spec` |
| Automations, the whole schema | `tape://docs/automation-schema` |
| Automations, one trigger, action or field type | `tape://docs/automation-schema/{block_type}` |
| Blocks, the index of the grammar (beta) | `tape://docs/block-spec` |
| Blocks, one block type (beta) | `tape://docs/block-spec/{type}` |
| `tape-fetch` results, every kind | `tape://docs/fetch-shapes` |
| `tape-fetch` results, one kind | `tape://docs/fetch-shapes/{type}` |

All resources are JSON (`application/json`), and *none needs a credential*. They read no Tape data and return the same answer to every caller, so a client can read them before you sign in. Every *tool*, by contrast, needs a credential, either a sign-in or a token.

To read a resource, a client uses the standard MCP methods:

-   `resources/list` returns the resources with a fixed URI.
-   `resources/templates/list` returns the URIs with a placeholder, such as `{field_type}`. Fill in the placeholder to read the part for one type.
-   `resources/read` with a URI returns the document as JSON text.

A placeholder value Tape doesn't know is refused with the JSON-RPC error `-32002`, and the message names the values Tape defines. If Tape can't serve a resource, the answer is `Error: this Tape resource could not be served.`

> Writing field values?
> 
> The accepted shape of each value depends on the field's `field_type`. Most wrong shapes are refused with `400`, but some are accepted and *clear the field silently*, for example a user ID that doesn't exist. Read the specification before a write, and read the record back after it.
> 
> -   The specification describes field *types in general*. For an app's own fields, their required flags and option lists, fetch the app itself.
> -   `field_type` is not `type`. A status field reads back as `category`, attachment and image both read back as `file`, and the single- and multi-value variants of one type accept different shapes. A single category or status field refuses a list with more than one option. A single user, date or attachment field keeps only the first entry of a list, and a single relation field keeps only one of the records, without an error.

> Your client can't read resources?
> 
> Use `tape-fetch`. It serves all six specifications under `type: "field_value_spec"`, `"filter_spec"`, `"view_spec"`, `"app_field_spec"`, `"automation_schema"` and `"block_spec"`.
> 
> Unlike the resources, it needs a credential, though no capability. Only `block_spec` takes a narrowing, `block_type` (for example `"report"`). Without it, you get the index of the block grammar, not the schemas of each type. The other types ignore a valid `block_type` and refuse an invalid one. So `"automation_schema"` serves the whole ~75 KB catalog. The `tape-fetch` result shapes are a resource only.

Resource URIs are stable public API. Clients bookmark them, and a person who attached one to a conversation keeps a reference to that exact string. Tape treats a changed URI as a breaking change, the same as a renamed tool.

The server offers tools and resources only. It has no MCP prompts, and it doesn't ask the client for sampling.

## Authentication

A client authenticates in one of two ways, and both act as you:

|  | Sign in with Tape | Personal access token |
| --- | --- | --- |
| **Setup** | Add the URL to your client and approve the connection in your browser | Create a token in Tape and paste it into the client's configuration |
| **What it may do** | What your client asks for, usually every [capability](https://developers.tapeapp.com/docs/api/capabilities) the Tape MCP tools use | Only the capabilities you grant the token, for example read-only |
| **What it may reach** | Every workspace and app you can reach | All, or only the workspaces and apps you select |
| **Works for** | Clients that support OAuth for remote MCP servers. Examples are Claude, Claude Code, ChatGPT, Cursor, VS Code, Codex and Gemini Enterprise | Any client that can send a header. Also servers or scripts without a browser |
| **Who can use it** | Organization members, admins and owners, not guests. Your organization may limit which clients members can connect | Organization members, admins and owners, not guests |
| **Missing capability** | Your client asks you to approve more access | The tool fails, and you create a new token |
| **Disconnect** | In Tape's settings, or by an organization admin | Revoke the token |

**Signing in is the default.** It needs no secret in a config file, and the connection renews itself in the background. Under the hood it's the [MCP authorization flow](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization), OAuth 2.1 with PKCE, so any client that implements it works. See [Build an MCP client](https://developers.tapeapp.com/docs/mcp/build-a-client).

**A token is the narrower choice.** Use one when the assistant should only read, should reach only some of your data, or runs where nobody can sign in.

### How Tape checks a credential

Both kinds travel in the same header, `Authorization: Bearer <credential>`. The server reads no other header and no cookie. A header with another scheme, such as `Basic`, or an empty `Bearer` counts as no credential.

-   **A sign-in token** is checked with Tape on *every* request. Nothing is cached, so a removed connection stops working on its next request.
-   **A personal access token** passes through unchecked. The developer API checks it on each tool call.

Connecting (`initialize`) and every tool call need a credential. Listing the tools, the resource methods and `ping` answer without one. The server tests only whether a credential is present. So a wrong personal access token still connects, and Tape refuses it at the first tool call.

### Errors at the connection level

These answers replace the JSON-RPC result. The body is JSON with `statusCode` and a fixed `message` that never repeats your token. Only a changed `Host` header gets a JSON-RPC error instead, with the message `Invalid Host header`.

| Situation | Status | What the client gets |
| --- | --- | --- |
| No credential when connecting or calling a tool | `401` | `WWW-Authenticate: Bearer resource_metadata="https://mcp.tapeapp.com/.well-known/oauth-protected-resource/mcp"`. A signing-in client starts there. |
| The sign-in token isn't active, for example expired, revoked, or the connection was removed or restricted by your organization | `401` | `WWW-Authenticate` with `error="invalid_token"`. The client refreshes the token or asks you to sign in again. |
| The sign-in token lacks a capability the tool needs | `403` | `WWW-Authenticate` with `error="insufficient_scope"` and a `scope` that lists the token's capabilities plus the missing ones. The client asks you to approve them, then retries. |
| Tape can't check the sign-in token right now | `503` | A `Retry-After` header. Retry shortly; your connection is unaffected. |
| A proxy changed the `Host` header | `403` | `403 Forbidden`. The request never reaches a tool. |

A `503` is never a `401`, so a client doesn't send you through the sign-in again for a problem on Tape's side. A personal access token never gets the `403` step-up. Its tool call fails instead, with the API's message naming the missing capability. See [Errors](https://developers.tapeapp.com/docs/mcp/supported-tools#errors) for the messages inside a tool result.

### Discovery for signing in

A client that gets the `401` reads the protected resource metadata at `https://mcp.tapeapp.com/.well-known/oauth-protected-resource/mcp`. The same document is also served at `https://mcp.tapeapp.com/.well-known/oauth-protected-resource`. It names:

-   `resource`, the endpoint `https://mcp.tapeapp.com/mcp`
-   `authorization_servers`, Tape's authorization server `https://api.tapeapp.com`
-   `scopes_supported`, the capabilities a Tape MCP connection asks for
-   `bearer_methods_supported`, which is `header`

Both URLs answer `GET` and `OPTIONS` from any origin, so a browser-based client can read them. The authorization server publishes its own metadata. See the [OAuth overview](https://developers.tapeapp.com/docs/api/oauth/overview).

## Which clients can connect

Any client that can call a remote MCP server over Streamable HTTP works. It signs in where it supports OAuth, or uses a token where it can set a request header. Clients that only run local servers connect through the [`mcp-remote`](https://developers.tapeapp.com/docs/mcp/connect#other-mcp-clients) bridge.

## Protocol details

-   **The endpoint answers `POST` only.** `GET` and `DELETE` answer `405` with `Allow: POST`. So opening the URL in a browser fails by design; to check the server, use the health endpoint.
-   **It's stateless.** The server returns no `Mcp-Session-Id`, ignores one a client sends, and answers in JSON. It never opens an SSE stream.
-   **Send both content types in `Accept`.** A `POST` must list `application/json` and `text/event-stream`. Without both, the server answers `406`.
-   **Send JSON.** `Content-Type` must be `application/json`, with or without a `charset`. Anything else answers `415`.
-   **The protocol version header is optional.** An `MCP-Protocol-Version` the server doesn't support answers `400`, and the message names the supported versions. An `initialize` with an unknown version gets the newest one the server supports.
-   **Malformed bodies.** A body that isn't JSON or isn't JSON-RPC answers `400`. A notification answers `202` with no body, and an unknown method gets JSON-RPC error `-32601`.
-   **The health endpoint** `GET https://mcp.tapeapp.com/health` answers `200` with `{"status":"ok"}`. It needs no credential and isn't cached. It shows that the MCP server runs, not that every part of Tape behind it does.
-   **Proxies must keep the `Host` header.** The server accepts only requests addressed to `mcp.tapeapp.com`. A gateway in front of it must forward `Host: mcp.tapeapp.com`, or every call fails with `403`.
-   **No CORS on the endpoint.** `/mcp` sends no CORS headers and ignores cookies, so a web page can't call it with your browser session.

## Good to know

-   **The Tape MCP Server is available on every plan.** Limiting which clients members may connect requires the Premium or Enterprise plan. See [For organization admins](https://developers.tapeapp.com/docs/mcp/connect#for-organization-admins).
-   **Building dashboards, forms and record layouts is in beta.** The other tools aren't. In Tape, reports, record layouts and rules are part of the Premium and Enterprise plans. See [Pricing](https://get.tapeapp.com/pricing/).
-   **Request bodies are limited to 128 KB.** The server answers a larger one with `413` and `Payload Too Large`, before a tool runs.
-   **Rate limits are shared with the rest of your credentials.** MCP tool calls draw on the same per-user budget as your other API traffic. Connecting a client doesn't buy extra throughput. See [Rate limits](https://developers.tapeapp.com/docs/mcp/rate-limits).
-   **Bytes never travel through MCP.** `tape-create-file-upload` creates an upload URL. The client sends the bytes to it directly. See [Work with files](https://developers.tapeapp.com/docs/mcp/tools-files).
-   **A failed tool call reaches the model.** It comes back as a tool result marked `isError`, with a message the assistant can explain or act on. See [Errors](https://developers.tapeapp.com/docs/mcp/supported-tools#errors).

## Next steps

-   [Connect to Tape MCP](https://developers.tapeapp.com/docs/mcp/connect): sign in from Claude, Claude Code, ChatGPT, Cursor, VS Code and other clients.
-   [Connect with a token](https://developers.tapeapp.com/docs/mcp/connect-with-token): get read-only or narrower access, also for clients without a browser.
-   [Supported tools](https://developers.tapeapp.com/docs/mcp/supported-tools): look up what each tool does and which capability it needs.
-   [Security best practices](https://developers.tapeapp.com/docs/mcp/security): what a connection can reach, and how to bound it.
-   [Build an MCP client](https://developers.tapeapp.com/docs/mcp/build-a-client): what a client needs to connect to Tape.
-   In the Help Center: [Tape MCP](https://help.tapeapp.com/en/articles/18449284-tape-mcp)
