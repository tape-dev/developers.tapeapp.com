---
id: supported-tools
title: Supported tools
sidebar_label: Supported tools
description: Every tool of the Tape MCP Server, what it does and doesn't do, and which capability it needs, from records to dashboards, forms and record layouts.
---

import { useEffect } from 'react';

export const AnchorRedirect = ({ map }) => {
  useEffect(() => { const h = window.location.hash.slice(1); if (map[h]) window.location.replace(map[h]); }, []);
  return null;
};

<AnchorRedirect map={{"list-apps": "/docs/mcp/tools-search-reference#list-apps", "list-records-shared-with-you": "/docs/mcp/tools-search-reference#list-records-shared-with-you", "search": "/docs/mcp/tools-search-reference#search", "fetch-one-thing-by-id": "/docs/mcp/tools-search-reference#fetch-one-thing-by-id", "list-workspaces": "/docs/mcp/tools-search-reference#list-workspaces", "find-people": "/docs/mcp/tools-search-reference#find-people", "query-records": "/docs/mcp/tools-search-reference#query-records", "read-a-discussion": "/docs/mcp/tools-comments-reference#read-a-discussion", "add-a-comment": "/docs/mcp/tools-comments-reference#add-a-comment", "create-records": "/docs/mcp/tools-records-reference#create-records", "update-a-record": "/docs/mcp/tools-records-reference#update-a-record", "create-a-view": "/docs/mcp/tools-databases-reference#create-a-view", "change-a-view": "/docs/mcp/tools-databases-reference#change-a-view", "create-a-workspace": "/docs/mcp/tools-databases-reference#create-a-workspace", "change-a-workspace": "/docs/mcp/tools-databases-reference#change-a-workspace", "upload-a-file": "/docs/mcp/tools-files-reference#upload-a-file", "list-automations": "/docs/mcp/tools-automations-reference#list-automations", "list-runs": "/docs/mcp/tools-automations-reference#list-runs", "read-one-run": "/docs/mcp/tools-automations-reference#read-one-run", "create-an-automation": "/docs/mcp/tools-automations-reference#create-an-automation", "change-activate-or-pause-an-automation": "/docs/mcp/tools-automations-reference#change-activate-or-pause-an-automation", "run-an-automation-once": "/docs/mcp/tools-automations-reference#run-an-automation-once", "create-an-app": "/docs/mcp/tools-databases-reference#create-a-database", "change-an-app": "/docs/mcp/tools-databases-reference#change-a-database", "finding-your-way-around": "/docs/mcp/tools-search", "records": "/docs/mcp/tools-records", "comments": "/docs/mcp/tools-comments", "structure": "/docs/mcp/tools-databases", "automations": "/docs/mcp/tools-automations", "rate-limits": "/docs/mcp/rate-limits"}} />

Use this reference to see what each tool of the Tape MCP Server does, what it doesn't do, and which capability it needs.

Your AI assistant combines the tools. It looks up an app, reads the records that match a condition, and writes a comment on the one that matters. The Tape MCP Server also builds a dashboard with reports, a form that creates records, or a record layout that decides how a record looks.

Your client receives every tool on connection, with a description written for the model. This page is the version for people. Each tool does what its [developer API](/docs/api/introduction) resource does, with the same `snake_case` keys, so the same capabilities and content access apply. Tools that read before they write also need the matching read capability, and the table below lists it. A tool's response can leave out some keys the API returns. For what each capability allows, see [Capabilities](/docs/api/capabilities).

Tape keeps tool names stable, because renaming or removing one breaks every client that calls it. With the block tools, two names changed. `tape-create-app` replaces `tape-create-database`, and `tape-update-app` replaces `tape-update-database`. If a prompt or an allowlist of yours names an old tool, change it to the new name.

## At a glance

| Tool | What it does | Capability |
| --- | --- | --- |
| **Search and read** | | |
| `tape-get-apps` | Every app you can see, with its workspace, a page at a time | `apps:read` |
| `tape-search` | Full-text search across apps and records | `apps:read` *or* `records:read` |
| `tape-fetch` | One app, record, view, workspace, automation, run or record layout by ID, the blocks of a dashboard or form, the connected account, or a specification | varies by `type`, see [below](#tape-fetch-by-type) |
| `tape-query-records` | List an app's records, optionally filtered, or run a saved view | `records:read` (+ `apps:read`) |
| `tape-list-shared-records` | Records you reach individually, outside the apps you can open | `records:read` |
| `tape-get-users` | Find people in your organization by name | `organization:read` |
| `tape-get-workspaces` | The workspaces you belong to | `workspaces:read` |
| **Work together** | | |
| `tape-get-comments` | A record's comments and their replies | `records.comments:read` |
| `tape-create-comment` | Post a comment, optionally with @mentions | `records.comments:edit` |
| **Records** | | |
| `tape-create-records` | Create one or more records in a database app | `apps:read` + `records:edit` |
| `tape-update-record` | Change field values on one record | `records:read` + `records:edit` (+ `apps:read`) |
| **Databases and views** | | |
| `tape-create-app` | Create a database app with its fields, or a dashboard or form (beta) with its first blocks | `apps:edit` |
| `tape-update-app` | Change an app's name, icon, description and title settings, a database's record name and fields, or a form's display settings (beta) | `apps:read` + `apps:edit` |
| `tape-create-view` | Create a saved view | `apps:edit` |
| `tape-update-view` | Change a saved view | `apps:edit` |
| `tape-create-workspace` | Create a workspace | `workspaces:edit` |
| `tape-update-workspace` | Change a workspace's name, description or icon | `workspaces:edit` |
| **Build dashboards, forms and record layouts (beta)** | | |
| `tape-update-blocks` | Create, update, move, delete and restore the blocks of a dashboard, a form or a record layout | `apps:edit` |
| `tape-update-record-layout` | Create a record layout, change its settings, or make it the default | `apps:edit` |
| **Files** | | |
| `tape-create-file-upload` | Create an upload URL for an attachment or image field | `records:edit` |
| **Automations** | | |
| `tape-get-automations` | Automations in the workspaces you administrate | `automations:read` |
| `tape-get-runs` | Runs, meaning what ran, when, and whether it worked | `automations:read` |
| `tape-create-automation` | Create an automation, paused | `automations:edit` |
| `tape-update-automation` | Change, activate or pause an automation | `automations:edit` |
| `tape-run-automation` | Run one automation now | `automations:run` |

A capability in parentheses is *conditional*, and only some calls need it. Without `apps:read`, `tape-update-record` *fails* on those calls, namely when you set a field that has no value yet. `tape-query-records` still answers in full, and only its diagnostics degrade. Grant `apps:read` alongside either way. [The capability table](/docs/mcp/connect-with-token#choose-capabilities) shows the same information by task.

`tape-search` is the only tool that accepts either capability. It returns only the kinds of results the credential may read.

A capability is necessary, never enough on its own. Your own permissions, a token's content access and some roles apply on top:

- Every automation tool, and `tape-fetch` with `type: "automation"` or `type: "automation_run"`, requires the **Admin** role in the app's workspace.
- `tape-update-workspace` requires the **Admin** role in the workspace.
- `tape-create-workspace` requires an organization role that permits creating workspaces, and a token with content access **All**.

### `tape-fetch` by type {#tape-fetch-by-type}

| `type` | Capability |
| --- | --- |
| `app`, `view` | `apps:read` |
| `record` | `records:read` |
| `workspace` | `workspaces:read` (+ `apps:read` for the workspace's apps) |
| `automation`, `automation_run` | `automations:read` |
| `app_blocks`, `record_layout` (beta) | `apps:read` |
| `self` | none |
| `field_value_spec`, `filter_spec`, `view_spec`, `app_field_spec`, `automation_schema`, `block_spec` (beta) | none |

Every type still needs a credential, even the ones that need no capability. Without `apps:read`, a workspace comes back with `apps: null` and a reason, not an error.

:::info Can a tool delete anything or manage access?
Only blocks can be deleted. `tape-update-blocks` deletes blocks of dashboards, forms and record layouts. Its `restore` command brings a block back with the `block_id` and `position` the delete returned. Blocks that couldn't be restored, such as callouts, can't be deleted. No tool removes a record, comment, app, workspace, automation, field, field option, view or record layout. A person removes them in the Tape app. No tool adds or removes members, shares a record, changes permission settings, or assigns a record layout. If an app has a [record-level access rule](https://help.tapeapp.com/en/articles/18449221-control-access-per-record) on a user field, adding a person to that field gives them access to the record, and removing them takes that access away, as it does in Tape. A new workspace of the type `open` gives every member of the organization full access.
:::

## Build dashboards, forms and record layouts {#build-dashboards-forms-and-record-layouts}

Create dashboards with reports, forms that create records, and record layouts that decide how a record looks. These parts of the Tape MCP Server are in beta. Creating and changing database apps isn't, and neither are dashboards, forms and record layouts in the Tape app.

| Task | Tool |
| --- | --- |
| Create a dashboard or a form with its first blocks | `tape-create-app` with `type: "dashboard"` or `"form"` |
| Change a dashboard's or form's name, icon, description and title settings, or a form's display settings | `tape-update-app` |
| Read blocks | `tape-fetch` with `type: "app_blocks"` or `"record_layout"` |
| Add, change, move, delete and restore blocks | `tape-update-blocks` |
| Create a record layout, change its settings, or make it the default | `tape-update-record-layout` |

A dashboard holds blocks such as headings, text, columns, tabs, toggles, lists and reports. A report shows grouped totals of an app's records, never the records themselves. A form creates records in one database app, its data source. A record layout arranges how the records of a database app look when they open, with a desktop tree and a mobile tree. The block grammar is the resource `tape://docs/block-spec`, also served by `tape-fetch` with `type: "block_spec"`.

`tape-update-blocks` runs all its commands as one change. If Tape refuses one command, it applies none. A `delete` returns the `block_id` and `position` that a `restore` command needs to put the block back. Keep them, because no read lists deleted blocks.

See [Build dashboards, forms and record layouts](/docs/mcp/tools-blocks) for what you can build, and its [technical reference](/docs/mcp/tools-blocks-reference) for each tool's arguments and errors.

### What stays in the Tape app or the API {#what-stays-in-the-tape-app-or-the-api}

The Tape MCP Server refuses these changes or has no tool for them. A person makes them in the Tape app, or a request to the [API](/docs/api/introduction) does:

- **Record layouts can't be deleted, assigned or pinned.** The Tape MCP Server creates a layout, changes its settings and makes it the default. Assigning it to people, user groups, guests or visitors stays in the Tape app or the API. A new layout reaches no one until it's the default or someone assigns or pins it.
- **A form's data source is set once.** `tape-create-app` sets the database app a form creates records in, and no tool changes it afterwards.
- **What submitters may do with their record stays closed.** A form created through MCP gives submitters no access to the record they submitted. `tape-create-app` and `tape-update-app` refuse `submission_access_level`.
- **A report counts only the records each viewer may see.** Setting `ignore_record_permissions` is refused, and so is deleting a report that has it.
- **Callouts can't be created, moved, restored or deleted.** `tape-update-blocks` reads a callout, changes its style and rules, and changes the blocks inside it. It refuses to delete a callout, or a block that holds one, because it couldn't restore it. Only the Tape app creates callouts.
- **A record layout's icon is an emoji.** Apps, records, fields and workspaces also take a built-in icon with a color.
- **Record reads don't include `created_via`.** The API returns it.

The refusals for reports, and for deleting a callout, come from the [access guard](/docs/mcp/security#the-access-guard). The tools have no argument for a form's `submission_access_level` or for changing its data source, so they refuse such a call themselves. The API itself doesn't create, move or restore callouts either.

### Limits

The limits of the block routes apply to the tools that write blocks. Tape caps the size of a request, the number of new blocks in one call, the number of blocks in a dashboard, form or record layout, how deep blocks nest, the entries of a list, the length of a rich text item or URL, and the number of record layouts of an app. A call over a cap is refused with an error that names it, and nothing is applied. Before that, the MCP server refuses a request body over 128 KB, before a tool runs.

A call that writes blocks costs more [rate limit](/docs/mcp/rate-limits) credits than a plain call, and so does reading all blocks of a dashboard, form or record layout. The cost is the same however many blocks the call holds. There is no idempotency key and no dry run. After a timeout, read the blocks back before you retry.

## Tool annotations

Every tool carries the standard MCP annotations. A client can use them to ask you before a write, or to treat a tool with extra care.

| Annotation | Set on | Meaning |
| --- | --- | --- |
| `readOnlyHint` | `tape-search`, `tape-fetch`, `tape-get-apps`, `tape-get-workspaces`, `tape-get-users`, `tape-get-comments`, `tape-get-automations`, `tape-get-runs`, `tape-query-records`, `tape-list-shared-records` | The tool reads only. |
| `destructiveHint` | every `tape-update-…` tool, and `tape-run-automation` | A wrong argument can overwrite or lose data with no way back. |
| `idempotentHint` | every read-only tool, and `tape-update-workspace` | Sending the same call twice has the same effect as sending it once. |
| `openWorldHint` | `tape-run-automation` only | It runs an automation on request, whose actions may send email, call other systems or delete data. Other writes can still trigger automations and webhooks. |

The `tape-create-…` tools set all four hints to `false`. They aren't idempotent, so a repeated call creates a second item. After a failed or timed-out create, check whether the item exists before you retry.

Two reads can have a side effect. `tape-fetch` with `type: "app_blocks"` creates a database app's main record layout if it's missing, as opening the app in Tape does, and adds a missing submit button to a form. Both `type: "app_blocks"` and `type: "record_layout"` can add missing references blocks to an old main record layout.

## Beta tools and arguments

These parts of the Tape MCP Server are in beta and can still change:

- `tape-update-blocks` and `tape-update-record-layout`. Their titles end with "(beta)", and their descriptions start with "BETA."
- The `dashboard` and `form` values of the `type` argument of `tape-create-app`, and changing a dashboard or form with `tape-update-app`. Creating and changing a database app isn't beta.
- The `tape-fetch` types `app_blocks`, `record_layout` and `block_spec`.
- The block specification resources `tape://docs/block-spec` and `tape://docs/block-spec/{type}`.

## Pagination

Tools that return long lists take two optional arguments, `limit` and `cursor`:

- `tape-get-apps`, `tape-search`, `tape-query-records`, `tape-list-shared-records`, `tape-get-automations` and `tape-get-runs` return one list.
- `tape-get-comments` returns two lists, comments and replies. Each has its own cursor argument, `comment_cursor` and `reply_cursor`, and `limit` applies to each list.
- `tape-get-users` takes `limit` but no cursor. When the matches equal `limit`, the list may be cut.
- `tape-get-workspaces` and `tape-fetch` don't paginate.

Each tool's `limit` description states its default and maximum. A paged result carries `has_more` and `next_cursor`.

1. Omit `cursor` for the first page.
2. Pass `next_cursor` back exactly as you received it, with the same other arguments as before.
3. Stop when `has_more` is `false`.

Keep `limit` the same for the whole listing. A cursor belongs to the tool and the query that started it. Tape refuses it with an `Error:` that says why when:

- it isn't a cursor Tape issued, or it's malformed
- it comes from another tool, or from the other list of `tape-get-comments`
- `limit` or the other arguments changed
- another version of the server issued it

To recover, start the listing again without `cursor`. See [Pagination](/docs/mcp/tools-search-reference#pagination) for the details.

## Errors

A tool that fails still answers with a normal result. The result is marked `isError: true`, and its text starts with `Error:` or names the invalid argument. Your AI assistant reads it and can explain or adapt.

| Cause | Message |
| --- | --- |
| An argument the tool doesn't take, or a value of the wrong shape | `MCP error -32602: Input validation error:` followed by the argument |
| An invalid cursor, or arguments that don't fit together | `Error:` followed by the reason |
| A missing capability on a personal access token | `Error: the Tape API refused the request`, followed by the API's reason, which names the capability, and the advice to create a new token |
| A missing role or permission | `Error:` followed by what your account lacks, for example the workspace admin role |
| The item doesn't exist, or you can't reach it | `Error: not found. This call named …`, followed by the IDs the call named |
| The item is outside a token's content access | `Error: not found, or outside this token's content selection.` followed by how to fix it |
| The rate limit is used up | `Error: Tape API rate limit exceeded. Wait`, followed by the seconds Tape reports, `before retrying.` |
| Tape refused the request for another reason, such as a wrong token or an invalid value | `Error: the Tape API rejected the request`, followed by the API's reason |
| Tape failed while handling the request | `Error: Tape failed while handling this request`, followed by the status, with the advice to read a write's target back before a retry |
| Tape couldn't be reached | `Error: the Tape API could not be reached. This is a Tape-side problem, not a problem with the request.`, with the same advice to read a write's target back before a retry |

When a command of `tape-update-blocks` sends `if_version` and the block changed since you read it, the message says so and nothing was applied. Only `update`, `move` and `delete` take `if_version`. Without it, the last write wins. Read the blocks again with `tape-fetch` (`type: "app_blocks"` or `"record_layout"`), then resend the call with the new `version` values. When Tape lists many problems at once, the message lists them all. When Tape refuses a value for a record, app, view, automation or block, or a record filter, the message can also name the grammar to read.

Some refusals look alike on purpose. Records, apps and workspaces you can't reach can also answer with a permission error. Views, automations and runs answer "not found" in both cases.

On a signed-in connection, a missing capability and an ended connection don't come back as tool errors. The server answers with `403` or `401`, and your client handles them. See [How Tape checks a credential](/docs/mcp/overview#how-tape-checks-a-credential).

## Search and read information

Find apps, records and people, and read what you need before you change anything. See [Search and read information](/docs/mcp/tools-search).

## Work together in Tape

Read the discussion on a record and add comments that mention your teammates. See [Work together in Tape](/docs/mcp/tools-comments).

## Create and update records

Add records to your apps and keep their field values up to date. See [Create and update records](/docs/mcp/tools-records).

## Manage databases and views

Create database apps and their fields, organize them in workspaces, and add views that show the right records. See [Manage databases and views](/docs/mcp/tools-databases).

## Work with files

Attach files to records, and put pictures on dashboards, forms and record layouts. See [Work with files](/docs/mcp/tools-files).

## Work with automations

Read automations and their run history, create and change them, and run one when you need it. See [Work with automations](/docs/mcp/tools-automations).

## Next steps

- [Connect to Tape MCP](/docs/mcp/connect): connect your client by signing in.
- [Connect with a token](/docs/mcp/connect-with-token): pick a read-only or narrower setup.
- [Build dashboards, forms and record layouts](/docs/mcp/tools-blocks): what you can build, and what stays in the Tape app.
- [Rate limits](/docs/mcp/rate-limits): how many calls you can make.
- [Security best practices](/docs/mcp/security): what a connected client can reach.
- [Tape MCP Server](/docs/mcp/overview#resources): read the specifications served as MCP resources.
- [Capabilities](/docs/api/capabilities): what each capability allows.
