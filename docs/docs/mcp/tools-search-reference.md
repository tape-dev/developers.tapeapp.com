# Search and read information: technical reference

> Details, example prompts and limits for the search and read information tools of the Tape MCP Server.

Find details, example prompts and limits for the tools on [Search and read information](https://developers.tapeapp.com/docs/mcp/tools-search).

All tools on this page only read. Each one carries `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true` and `openWorldHint: false`. The one exception to "only read" is noted under [Fetch one thing by ID](#fetch-one-thing-by-id).

Every tool refuses an argument it doesn't declare. The error names the unknown argument and lists the ones the tool takes, and nothing is done.

## List apps

`tape-get-apps`

Returns the apps the token can see, a page at a time, with the workspace each one belongs to. Start here when you have no IDs yet. Tape organizes data as workspaces, which hold apps, which hold records.

| Argument | Required | Description |
| --- | --- | --- |
| `workspace_id` | No | Return only the apps of this workspace. |
| `limit`, `cursor` | No | See [Pagination](#pagination). |

The result has `total`, `apps`, `has_more` and `next_cursor`. `total` counts every app the call can see, not only the ones on this page. Each app comes with `app_id`, `name`, `slug`, `type`, `workspace_id` and `workspace_name`. A database app also has `record_name`. `description`, `icon` and `record_icon` appear when they're set, see [Icons](#icons). The list holds no fields and no records.

```json
{
  "total": 583,
  "apps": [
    {
      "app_id": 90240,
      "name": "Projects",
      "slug": "projects",
      "record_name": "Project",
      "type": "database",
      "workspace_id": 22695,
      "workspace_name": "Operations",
      "description": "Client projects and their budgets.",
      "icon": { "type": "emoji", "emoji": "🚀" }
    }
  ],
  "has_more": true,
  "next_cursor": "eyJ2IjoxLCJ0IjoidGFwZS1nZXQtYXBwcyIs..."
}
```

**Example prompts:**

-   "What apps do we have in Tape?"
-   "Which apps are in the Sales workspace?"
-   "Find the app where we track candidates"

**Good to know:**

-   **Apps you can see aren't everything you can reach.** Someone can share a record with you inside an app you can't open. This tool lists no app for it, so use `tape-list-shared-records` for the other half.
-   **Only database apps have records.** An app has the `type` `database`, `dashboard` or `form`. Only database apps have records and fields, so pass only a database `app_id` to a record or field tool.
-   **Names aren't unique across workspaces.** Tell two apps apart by `workspace_name`. To find one app by name, `tape-search` with `types: ["app"]` is shorter.
-   **An empty list isn't an error.** It means the token sees no app.
-   **A smaller page saves context, not rate budget.** Each page costs as much as reading the whole list.
-   **A cursor from a workspace listing needs the same `workspace_id`.** Send it with the `workspace_id` the listing started with, or start a new listing.
-   **A token limited to selected content sees a shorter list.** With `workspace_id` set to a workspace outside its selection, the call is refused.

## List records shared with you

`tape-list-shared-records`

Lists the records the token reaches *individually*, through a share or a permission rule, in apps it can't otherwise see. It's the only tool that lists these records. Rows are previews, newest first, with up to 100 records per page. The result has `shared_records`, `has_more` and `next_cursor`. Each row carries `record_id`, `app_id`, `app_name`, `app_record_id`, `title`, `record_url`, `created_on`, `created_on_utc` and `created_by`, and no field values.

The tool takes only `limit` and `cursor`, see [Pagination](#pagination).

**Example prompts:**

-   "What is shared with me?"
-   "Take stock of everything this account can reach"
-   "Are there records I can see outside my own apps?"
-   "List what is shared with me and summarize the newest one"

**Good to know:**

-   **Pair it with `tape-get-apps`.** That one lists what the assistant can browse. This one lists what reaches it from outside, and together they give the whole picture.
-   **These are records you can reach.** Not every one was shared with you. A permission rule can list a record because you created it or because a field names you.
-   **A record shared with you inside an app you can see isn't listed.** Read that one with `tape-query-records` on its app.
-   **The row's app is usually one the token can't read.** So `tape-fetch` with `type: "app"`, or `tape-query-records` on that `app_id`, is often refused. Read a row in full with `tape-fetch` and `type: "record"`.
-   **There is no total, and an empty list proves nothing.** A token limited to selected workspaces or apps narrows this list without saying so. Tape doesn't record the date a record was shared.

## Search

`tape-search`

Searches app names and record titles and content across everything the token can reach, best match first. This includes records shared with it individually in apps it can't otherwise open. Use it when you have words, not IDs. Results are previews, enough to identify something and then read it, with up to 100 results per page.

| Argument | Required | Description |
| --- | --- | --- |
| `text` | Yes | The words to find. Plain words only, with no wildcard or boolean syntax. Text made only of punctuation and text that is too long are refused. Send the same text on every page. |
| `types` | No | `["app"]`, `["record"]` or both. Default is both. |
| `workspace_ids` | No | Only results in these workspaces. |
| `app_ids` | No | Only results in these apps. |
| `created_by_user_ids` | No | Only results these people created. |
| `created_at_from_utc`, `created_at_to_utc` | No | Creation time range, in UTC as `YYYY-MM-DD HH:mm:ss`. |
| `last_modified_at_from_utc`, `last_modified_at_to_utc` | No | Last change range, in UTC as `YYYY-MM-DD HH:mm:ss`. |
| `limit`, `cursor` | No | See [Pagination](#pagination). |

Omit an ID list rather than send `[]`. An empty list is refused rather than read as "all".

The result has `results`, `has_more` and `next_cursor`. Each result has an outer `type` of `app` or `record`. An app result carries the same preview as `tape-get-apps`, where the inner `type` is the app's kind. A record result carries `record_id`, `app_id`, `app_name`, `app_record_id`, `title`, `record_url`, `created_on`, `created_on_utc` and `created_by`.

```json
{
  "results": [
    {
      "type": "record",
      "record": {
        "record_id": 180528192,
        "app_id": 90240,
        "app_name": "Projects",
        "app_record_id": 1,
        "title": "Website relaunch",
        "record_url": "https://tapeapp.com/acme/record/180528192",
        "created_on": "2026-12-19 17:09:26",
        "created_on_utc": "2026-12-19 16:09:26",
        "created_by": { "type": "user", "user_id": 503867, "name": "Juliet Adams" }
      }
    }
  ],
  "has_more": false,
  "next_cursor": null
}
```

**Example prompts:**

-   "Find the record for the Meyer project"
-   "Is there already a record for this customer?"
-   "Which apps mention onboarding?"
-   "Find everything about onboarding created in the CRM workspace last week"

**Good to know:**

-   **Search returns no field values and no total.** Use `has_more` to decide whether more results exist. Read a record in full with `tape-fetch`.
-   **A missing result only means your words didn't match.** To see which apps exist, use `tape-get-apps`. To list what is shared with you, use `tape-list-shared-records`.
-   **Search can't select records by field value.** "All records where status is open" is `tape-query-records` with filters.
-   **Search narrows instead of refusing.** It needs `apps:read` or `records:read`, and a token with only one of them sees only that kind of result. A token with only `apps:read` returns no records at all, see [the capability rules](https://developers.tapeapp.com/docs/api/capabilities#four-rules-worth-knowing). A token limited to selected content finds only results inside its selection.

## Fetch one thing by ID

`tape-fetch`

Reads one thing by its ID. `type` chooses what is read and shapes the whole result, which has the form `{"type": <type>, "<type>": {...}}`. `self` is the exception, because its three parts sit next to `type`. A `record` result also carries a `field_schema`. With `type: "self"`, it returns the account the token acts as, which is the fastest way to confirm a connection. It also serves the static specifications that are otherwise [specification resources](#specification-resources).

| Argument | Required | Description |
| --- | --- | --- |
| `type` | Yes | What to read. One of the types in [Fetch types](#fetch-types). |
| `id` | For `app`, `app_blocks`, `record`, `view`, `workspace` and `automation` | The numeric ID to read. Omit it for every other type. |
| `run_id` | For `automation_run` | A string, passed back exactly as `tape-get-runs` returned it. Letters, digits, `-` and `_` only. |
| `record_layout_id` | For `record_layout` | A string, taken from `record_layouts` of an `app_blocks` read. |
| `platform` | No | `desktop` or `mobile`, for `record_layout` only. Default is `desktop`. |
| `block_type` | No | For `block_spec` only. Returns the schemas of one block type. |

No type is paginated. There is no type for files, users, comments or single blocks. Read comments with `tape-get-comments` and people with `tape-get-users` or `type: "self"`. Dashboards, forms and record layouts are read through `app_blocks` and `record_layout`.

**Example prompts:**

-   "Which Tape account am I connected as?"
-   "Show me the field structure of the Deals app"
-   "What does this view filter on?"
-   "Read record 4711"

**Good to know:**

-   **The types need different capabilities**, so one token reads some and not others. The table in [Fetch types](#fetch-types) lists them. A refusal that names a capability needs a person to create a new token, or to approve the capability when you signed in.
-   **A missing address is refused with a hint.** Without `id`, `run_id` or `record_layout_id`, the error names the argument the type needs and where to find it.
-   **Run IDs can't be built.** `tape-get-runs` is the only place one comes from. Don't parse it into a number. See [Automations](https://developers.tapeapp.com/docs/mcp/tools-automations-reference).
-   **Only `block_spec` takes a per-type narrowing**, through `block_type` (for example `"report"`). The other documentation types serve their whole document. That matters most for `automation_schema`, the largest of these documents. Prefer the resource form if your client reads resources.
-   **A Tape ID is unique only within its own kind.** The sequences overlap, so a wrong `type` doesn't reliably fail. Reading a record ID with `type: "app"` can return a real, unrelated app. Take `type` from wherever you got the ID.
-   **Reading the blocks of a database app can create its main record layout.** If the app has none yet, `type: "app_blocks"` creates it, as opening the app in Tape does. It can also add a missing submit button to a form, as opening the form in Tape does. Both `type: "app_blocks"` and `type: "record_layout"` can add a missing references block to an old main record layout.
-   **`record` reads don't report `comment_count`.** Its absence there isn't zero. `tape-query-records` reports it.
-   **A calculation field that hasn't computed yet is missing from a record read.** It looks exactly like an empty field. The field's `script` in `type: "app"` tells the two apart.

## Fetch types

Each type of `tape-fetch` returns one kind of result. The shape of each kind is in the resource `tape://docs/fetch-shapes`, or `tape://docs/fetch-shapes/{type}` for one kind.

| Type | Address | Capability | Returns |
| --- | --- | --- | --- |
| `app` | `id` | `apps:read` | The app preview plus its `fields` and `views`. |
| `record` | `id` | `records:read` | `field_schema` plus the record with its field values. |
| `view` | `id` | `apps:read` | A saved view's layout, sort, filters, field settings and grouping. |
| `workspace` | `id` | `workspaces:read`, and `apps:read` for its apps | The workspace plus its apps. |
| `automation` | `id` | `automations:read` | One automation's definition. |
| `automation_run` | `run_id` | `automations:read` | One run plus its step log. |
| `app_blocks` (beta) | `id` | `apps:read` | The blocks of a dashboard or form, or the record layouts of a database app. |
| `record_layout` (beta) | `record_layout_id` | `apps:read` | One record layout with the blocks of one platform. |
| `self` | none | none | The user, the token and the tools it can use. |
| `field_value_spec` | none | none | The field value specification. |
| `filter_spec` | none | none | The filter specification. |
| `view_spec` | none | none | The view specification. |
| `app_field_spec` | none | none | The field definition specification. |
| `automation_schema` | none | none | The automation schema. |
| `block_spec` (beta) | none | none | The block specification, or one block type with `block_type`. |

Every type needs a credential, also the ones that need no capability.

### app

The app preview, as in `tape-get-apps`, plus `hide_name`, `hide_name_sidebar_navigation`, `fields` and `views`.

Every field has `field_id`, `slug`, `label`, `field_type`, `type`, `required`, `writable`, `primary`, `always_hidden`, `hidden_if_empty` and `show_description`. It has `settings` unless it's a `created_by` or `last_modified_by` field, and `icon` and `description` when they're set.

-   `type` is a hint only. Dispatch on `field_type`.
-   `primary` is `true` on the one field whose value names every record of the database app.
-   A status field reads `required: true`, because Tape requires a status on every record.
-   `writable` is `false` for the fields Tape computes. Never send a value for one.
-   `settings` holds every setting of the field, in the shape `tape-update-app` takes. See [Field types and settings](https://developers.tapeapp.com/docs/mcp/tools-databases-reference#field-types-and-settings).

Each field type adds its own keys:

| Field type | Extra keys |
| --- | --- |
| Category, status | `options` (each with `id`, `label` and, for status, `means_completed`), `multiple` |
| Text | `format` |
| Date | `is_due_date_of_status_field` |
| Email, phone, link | `label_setting`, `only_allow_single_entry`, `custom_labels` |
| User, attachment, image | `multiple`, `only_allow_single_entry` |
| Calculation | `script`, `return_type`, `unit`, `prefix`, `suffix`, `decimals` |
| Number | `unit`, `prefix`, `suffix`, `decimals`, `number_format`, `disallow_negative_values` |
| Relation | `referenced_apps` (each with `app_id` and `name`), `multiple`, `only_allow_single_entry` |

Each entry in `views` has `view_id`, `name` (or `null`), `is_default` and `layout`. A private view is left out of this list, also for its owner.

### record

`field_schema` plus the record. The record has `record_id`, `app_id`, `app_record_id`, `title`, `record_url`, `created_on`, `last_modified_on` (each with its `_utc` twin), `created_by`, `last_modified_by` and `fields`. The shapes are the same as in [Query records](#query-records).

### view

`view_id`, `app_id`, `name` (or `null`), `is_default`, `private`, `layout` (`table`, `list` or `board`), `sort_by` (or `null`), `sort_desc`, `filters`, `fields`, `split_by` (or `null`), `show_progress`, `table` and `board`. Every key is present, also when its value is `null`. `fields` maps each field ID to its display settings. `table` and `board` are filled only for the view's own layout.

A view's `split_by` is the only grouping Tape returns. `tape-query-records` has none. A view that doesn't exist, a view private to someone else and a view in an app you can't see all answer the same "not found".

### workspace

The workspace, as in `tape-get-workspaces`, plus `apps`. This type can answer partially. When Tape refuses to list the apps, `apps` is `null` and `apps_unavailable_reason` says why. `null` means the apps couldn't be read, not that there are none.

### automation and automation\_run

`automation` returns one automation's trigger, filter and actions. `automation_run` returns the same object as a row of `tape-get-runs`, plus `logs`. Each log entry has `step_id`, `type`, `status`, `label`, `messages`, `action_id`, `record_id`, `logged_at` and `logged_at_utc`.

Both need the **Admin** role in the automation's workspace. Without it, every refusal looks alike. See [Automations](https://developers.tapeapp.com/docs/mcp/tools-automations-reference).

### app\_blocks and record\_layout (beta)

`app_blocks` depends on the app's type.

-   A dashboard returns `app_id`, `app_type`, `root_block` and `system_blocks`.
-   A form returns the same plus `form`, with `data_source_app_id`, `display_type`, `submission_access_level` and `dynamic_height`.
-   A database app returns `record_layouts`, each with `record_layout_id`, `name`, `is_main`, `is_default`, `position`, `mobile_layout_mode` and `root_block_ids` for desktop and mobile. `default_record_layout_id` is the layout you open in Tape. A layout assigned to you wins over the app's default.

`record_layout` returns one layout with its settings, `app_id`, `icon`, `platform`, `root_block` and `system_blocks`. Each block has `block_id`, `type`, its payload, `version`, `rules`, and `children` when it has any. A stored block that breaks a rule of the API also has `validation_issues`. See [Build dashboards, forms and record layouts](https://developers.tapeapp.com/docs/mcp/tools-blocks-reference#read-blocks).

### self

`self` returns three parts.

-   `user` has `user_id`, `org_id`, `org_name`, `name`, `email`, `status`, `role`, and `short_name` and `job_description` when set. `role` is the organization role, not a role in any workspace.
-   `authentication` has `method` (`personal_access_token`, `oauth_access_token` or `user_key`), `scopes` and `content_access`. `scopes: null` means an unrestricted legacy user API key, and `[]` means nothing is granted. `content_access` has `scope` (`all` or `selected`) and the `workspace_ids` and `app_ids` of the selection. For a legacy user API key it's `null`.
-   `current_tool_access` has one entry per tool, computed from the token's capabilities.

Each `current_tool_access` entry has a `status` of `available`, `unavailable` or `partial`. It lists `missing_scopes` and `conditional_scopes`, and for `tape-fetch` the `arms`, which are its types. `available` only means the capabilities don't block the call. The content selection, workspace roles and permissions in Tape still apply.

## List workspaces

`tape-get-workspaces`

Returns the workspaces you're a member of, as `total` and `workspaces`. Each workspace has `workspace_id`, `name`, `slug`, `type`, and `description` and `icon` when set. It takes no arguments and isn't paginated. Read the type before you create anything inside a workspace, because it decides who else sees what you put there.

| Type | Who has access |
| --- | --- |
| `open` | Every organization member, with full access to view, edit and share records. |
| `default` | Every organization member, with full access, and everyone is made a member. |
| `closed` | Visible to the organization, with no access until you're invited. |
| `private` | Invited people only. |

**Example prompts:**

-   "Which workspaces do I have access to?"
-   "Is the Finance workspace private?"
-   "Where should I put a new app for the recruiting team?"

**Good to know:**

-   **This lists your memberships, not the organization.** Other workspaces may exist that the list doesn't show. An empty list means you're a member of none.
-   **Names aren't unique.** When two match, the assistant asks which one.
-   **To list a workspace's apps**, use `tape-get-apps` with `workspace_id` or `tape-fetch` with `type: "workspace"`.

## Find people

`tape-get-users`

Looks up people in the organization by name and returns `matches`, each with `user_id` and `name`, which an @mention needs. To assign someone in a user field, you often don't need it, because a user field also accepts a plain name. Look up the ID when a wrong guess would matter.

| Argument | Required | Description |
| --- | --- | --- |
| `query` | Yes | A part of the name. Matches a user's name and short name, ignoring case. "ann" finds "Joanna". |
| `limit` | No | How many matches to return. |

```json
{
  "matches": [
    { "user_id": 503867, "name": "Juliet Adams" }
  ]
}
```

**Example prompts:**

-   "What is Will's user id?"
-   "Are there two people called Miller in our organization?"
-   "Who should I assign this to, find me Juliet"

**Good to know:**

-   **Returns only IDs and names**, never email addresses or phone numbers.
-   **Can't list the whole organization.** A query is required.
-   **The match isn't fuzzy.** If nothing matches, try a shorter part of the name.
-   **There is no total and no paging.** When the number of matches equals `limit`, the list may be cut, so narrow the query.
-   **Excludes deactivated users**, so you won't find someone who has left.
-   **Organization guests can't use it.** Tape refuses the call for that role.
-   **When several people match**, the assistant asks you which one.
-   **To find out who you are**, use `tape-fetch` with `type: "self"` instead.

## Query records

`tape-query-records`

Lists the records of one database app, or runs one of its saved views. Each record comes back with its field values, so you rarely need a follow-up read per row. Supports filters by field value, selecting only the fields you need, and pages of up to 500 records.

| Argument | Required | Description |
| --- | --- | --- |
| `mode` | Yes | `app` lists an app's records, newest first by `record_id`. `view` runs a saved view with its stored filters and sort. |
| `app_id` | With `mode: "app"` | The database app to list. |
| `view_id` | With `mode: "view"` | The saved view to run, from `tape-fetch` with `type: "app"`. |
| `filters` | No | Only with `mode: "app"`. See [Filters](#filters). `[]` is the same as no filters. |
| `select_fields` | No | The fields to return, as field IDs, slugs or both. `[]` returns every field. |
| `limit`, `cursor` | No | See [Pagination](#pagination). The cursor is bound to `select_fields` and `filters`. |

```json
{
  "mode": "app",
  "app_id": 90240,
  "filters": [{ "field_id": 965006, "type": "status", "match_type": "incomplete" }],
  "select_fields": ["title", "budget"]
}
```

The result has `total`, `field_schema`, `records`, `has_more` and `next_cursor`, plus `unresolved_fields` and `unresolved_filters` when they apply.

-   **`field_schema`** maps each field ID, as a string, to its `external_id`, `label`, `field_type` and `type`. It covers the fields of the records returned.
-   **Each record** has `record_id`, `app_id`, `app_record_id`, `title`, `record_url`, `created_on`, `last_modified_on` (each with its `_utc` twin), `created_by`, `last_modified_by`, `comment_count` and `fields`.
-   **`fields`** holds one `{"field_id", "values"}` entry per field that has a value.
-   **`created_by` and `last_modified_by`** can be a user or an automation. `last_modified_by` can also be an anonymous share visitor with a generated name. Switch on their `type`, because the IDs are of different kinds. Each is `null` when Tape knows no author.

```json
{
  "total": 1,
  "field_schema": {
    "965007": { "external_id": "budget", "field_type": "number", "type": "number", "label": "Budget" },
    "965009": { "external_id": "title", "field_type": "single_text", "type": "text", "label": "Title" }
  },
  "unresolved_fields": [],
  "unresolved_filters": [],
  "records": [
    {
      "record_id": 180528192,
      "app_id": 90240,
      "app_record_id": 1,
      "record_url": "https://tapeapp.com/acme/record/180528192",
      "title": "Website relaunch",
      "created_on": "2026-12-19 17:09:26",
      "created_on_utc": "2026-12-19 16:09:26",
      "last_modified_on": "2026-12-19 17:09:26",
      "last_modified_on_utc": "2026-12-19 16:09:26",
      "created_by": { "type": "user", "user_id": 503867, "name": "Juliet Adams" },
      "last_modified_by": { "type": "user", "user_id": 503867, "name": "Juliet Adams" },
      "comment_count": 0,
      "fields": [
        { "field_id": 965009, "values": [{ "value": "Website relaunch" }] },
        { "field_id": 965007, "values": [{ "value": 12000, "formatted": "EUR12,000.00" }] }
      ]
    }
  ],
  "has_more": false,
  "next_cursor": null
}
```

**Example prompts:**

-   "List all open deals over 10,000 euro"
-   "Run the 'Overdue tasks' view and summarize it"
-   "Which records in this database have no owner set?"
-   "Export the contacts database as a table"

**Good to know:**

-   **There is no sorting and no aggregation.** No argument sorts the list or sums, counts or groups values. A saved view run with `mode: "view"` uses its own sort and filters. Its grouping is read with `tape-fetch` and `type: "view"`.
-   **`mode: "view"` refuses `filters`, even `[]`.** A view's filters can't be narrowed further here. Use `mode: "app"` with filters, or read the view as it is stored.
-   **`total` is an estimate.** It can change between pages. Stop on `has_more`.
-   **Dispatch on `field_type`, not `type`.** A status field reads back as `category`, attachment and image both as `file`. A value you read isn't a value you can write back as is, see `tape://docs/field-value-spec`.
-   **A field with no value is left out of the row.** So a misspelled `select_fields` entry looks exactly like an empty field. `record_id` and the other record properties come back on every row and can't be selected.
-   **Check `unresolved_fields`.** It lists each selected field that matched nothing, as `requested` with a `reason`. `no_such_field` means the app has no such field. `empty_on_this_page` means no record on this page has a value. `not_on_records` means a created or last modified field, which a row never carries. `unknown` means the tool couldn't tell, so read the app again before you conclude anything. An empty list means every selected field was found. A missing key means you selected no fields.
-   **Check `unresolved_filters` before you trust a count.** Tape drops a filter it can't resolve, and you get more records than you asked for, with a matching `total`. Each entry has the filter and a `reason`. `unknown_field` means no such field. `field_type_mismatch` means the filter doesn't fit the field. `duplicate_meta_filter` means a second `app_record_id` filter. An empty list means every filter ran. A missing key means no filter was sent.
-   **`apps:read` is conditional here and never makes the call fail.** The tool uses it only to explain an entry in `unresolved_fields`. Without it, the records still come back in full, and that entry's `reason` is `unknown`.
-   **Calculation fields are readable and filterable**, but no tool writes them.
-   **Field settings such as options, units and required flags** come from `tape-fetch` with `type: "app"`.
-   **A token limited to selected content** is refused for an app outside its selection.

## Specification resources

Tape serves its reference specifications as MCP resources. A client lists the fixed ones with `resources/list`, lists the templates with `resources/templates/list` and reads either with `resources/read`. Templates don't appear in `resources/list`. All resources are JSON, need no credential and read no Tape data. None is subscribable.

| Resource | Holds | `tape-fetch` type |
| --- | --- | --- |
| `tape://docs/field-value-spec` | For each field type, whether it's writable, the accepted value shapes, how to clear it, whether a read value can be written back, and its traps. | `field_value_spec` |
| `tape://docs/field-value-spec/{field_type}` | One field type plus the general rules. | none |
| `tape://docs/filter-spec` | The general filter rules, where filters are accepted, the match types of each field type and the meta filters. | `filter_spec` |
| `tape://docs/filter-spec/{field_type}` | One field type plus the rules, surfaces and meta filters. | none |
| `tape://docs/view-spec` | The `fields`, `split_by`, `table` and `board` settings of a view. | `view_spec` |
| `tape://docs/app-field-spec` | How to define each field type when you create or change an app. | `app_field_spec` |
| `tape://docs/app-field-spec/{field_type}` | One field type plus the general rules. | none |
| `tape://docs/automation-schema` | Every trigger, action and condition operator. | `automation_schema` |
| `tape://docs/automation-schema/{block_type}` | One trigger, action or field type. | none |
| `tape://docs/block-spec` (beta) | The block grammar of dashboards, forms and record layouts. | `block_spec` |
| `tape://docs/block-spec/{type}` (beta) | One block type. | `block_spec` with `block_type` |
| `tape://docs/fetch-shapes` | The result shape of every `tape-fetch` type, with notes on reading it. | none |
| `tape://docs/fetch-shapes/{type}` | The result shape of one type, plus the notes that hold for every type. The specification types share one section. | none |

**Good to know:**

-   **Templates take the field's own `field_type`.** A coarse filter `type` such as `text` or `contact` is refused, and the error lists the valid values. So is an unknown value.
-   **The automation template resolves in order.** `{block_type}` is first matched against trigger types, then action types, then field types.
-   **The `tape-fetch` types need a credential.** The resources don't. Use the types only when your client can't read resources.
-   **Read a resource through your client's resource interface.** Don't pass a `tape://` address to a tool that fetches URLs.

## Filters

`tape-query-records` takes `filters`, a flat list in which every filter must match. There is no OR. Each filter has `field_id`, `type`, `match_type` and `values`.

-   Take `type` from the filter specification, not from the app read. It's the coarse filter type of the field. A status field filters as `status`, although the app read reports `category`.
-   `values` holds objects, such as `[{"value": 5}]`. An empty `values` is refused when the filter needs a value. `empty` and `not_empty` on any field need none, and neither do `completed` and `incomplete` on a status field, `include_active_user`, and date filters that already name the day or period, such as `today`, `current_month` or a `weekday`.
-   Most match types read only the first entry of `values`, and the tool refuses several values for them. One case passes without an error. `equal` with several values on a single category, single user, single relation, created by or last modified by field matches only the first. To match any of several values, use `any`.
-   A `match_type` the field doesn't support is refused.
-   `field_type` is accepted and ignored here. `tape-create-view` and `tape-update-view` require and check it.

The match types depend on the field type.

| Field type | Match types |
| --- | --- |
| Text (`single_text`, `multi_text`) | `equal`, `not_equal`, `contains`, `not_contains`, `starts_with`, `ends_with`, `empty`, `not_empty` |
| Number, unique ID | `equal`, `not_equal`, `smaller`, `smaller_or_equal`, `larger`, `larger_or_equal`, `empty`, `not_empty` |
| Single category, single relation, single user, created by, last modified by | `equal`, `not_equal`, `any`, `none`, `empty`, `not_empty` |
| Multi category, multi relation, multi user | `equal`, `contains`, `any`, `none`, `empty`, `not_empty` |
| Status | `equal`, `not_equal`, `any`, `none`, `empty`, `not_empty`, `completed`, `incomplete` |
| Date, date range, created on, last modified on | `equal`, `not_equal`, `empty`, `not_empty`, `before`, `after`, `on_or_before`, `on_or_after`, `within`, `on_weekday`, `in_quarter_of_year`, `in_month_of_year` |
| Calculation | All text, number and date match types |
| Email, phone | `fully_includes`, `contains`, `not_contains`, `starts_with`, `ends_with`, `empty`, `not_empty` |
| Link | `contains`, `not_contains`, `starts_with`, `ends_with`, `empty`, `not_empty` |
| Location | `contains`, `not_contains`, `empty`, `not_empty` |
| Attachment, image | `equal`, `not_equal`, `contains`, `not_contains`, `starts_with`, `ends_with`, `empty`, `not_empty` |
| Checklist | `equal`, `not_equal`, `contains`, `not_contains`, `empty`, `not_empty`, `before`, `after`, `on_or_before`, `on_or_after`, `within` |

**Date filters.** A filter on a date field needs one more key, unless it's `empty` or `not_empty`. To compare with a day, send `relative_date_type`. Use `exact_date` with the date in `values`, `today` without `values`, or a relative value such as `num_days_before` with `[{"value": {"offset_amount": 7}}]`. For `within`, send `relative_date_range_type` instead, such as `current_month`, `past_week` or `exact_range`, which takes the start in `values` and the end in `end_date`. `on_weekday` takes `weekday`, `in_quarter_of_year` takes `quarter_of_year` and `in_month_of_year` takes `month_of_year`. When `values` holds a date and the date type is missing, the tool refuses the call, because Tape would refuse the whole read. A calculation field that returns a date takes the same keys, with a date sent as `[{"value": {"date": "2026-01-31"}}]`. See [Operand keys](https://developers.tapeapp.com/docs/api/resource/filter#operand-keys) for every value.

**Other operands.** User, created by and last modified by fields accept `include_active_user`, which matches the connected user. On a checklist field, `entry_property` names the part of an entry to compare, and it decides which match types work. `title` takes `contains`, `not_contains`, `empty` and `not_empty`. `status` takes only `equal`, with `true` for completed and `false` for open. `assignee` takes `equal`, `not_equal`, `empty` and `not_empty`, and `equal` and `not_equal` also accept `include_active_user`. `due_date` takes all of the checklist match types except `contains` and `not_contains`. Except with `empty` and `not_empty`, it needs `relative_date_type`, or `relative_date_range_type` for `within`, like a date field, but it has no `exact_range`. Without `entry_property`, only `empty` and `not_empty` work, and they test whether the field has any entry.

**Meta filters.** Three filters need no `field_id`. Their `type` carries the name.

-   `created_at` and `last_modified_at` take `before`, `after`, `on_or_before` and `on_or_after` with a fixed date or time in UTC, never a relative one. They need no `relative_date_type`. The bound itself is always included, so `after` works like `on_or_after` and `before` like `on_or_before`. A date without a time means 00:00 UTC. To include all of January 31, send `on_or_before` with `2026-01-31T23:59:59.999Z`. A range is two filters, one per bound.
-   `app_record_id` takes the number match types. Only the first `app_record_id` filter runs.

## Pagination

`tape-get-apps`, `tape-search`, `tape-list-shared-records`, `tape-query-records`, `tape-get-comments`, `tape-get-automations` and `tape-get-runs` return pages.

-   **Ask for a page size with `limit`.** Keep it the same for the whole listing. Without it, the tool uses its default page size.
-   **Continue with `cursor`.** Pass `next_cursor` from the previous page back exactly as received, with the same arguments as before. Omit it for the first page.
-   **Stop when `has_more` is `false`.** `has_more` is `true` exactly when `next_cursor` isn't `null`.
-   **Two listings can end with one empty page.** That happens in `tape-query-records` and in the comments list of `tape-get-comments` when the last entries fill a page exactly. The other listings normally end without one. A short page isn't always the last one, so go by `has_more`.
-   **A cursor belongs to one listing.** A cursor from another tool, or sent with changed arguments or a different `limit`, is refused.

`tape-get-workspaces` and `tape-get-users` return one list without a cursor. `tape-fetch` returns one item.

## Timestamps

Every timestamp comes as two keys. The plain one, such as `created_on`, is in your timezone without an offset. Its `_utc` twin, such as `created_on_utc`, is in UTC as `YYYY-MM-DD HH:mm:ss`. Sort and compare on the `_utc` key.

## Icons

Apps (`icon`, and `record_icon` on a database app), workspaces (`icon`) and fields (`icon`) report their icon as an object.

```json
{"type": "emoji", "emoji": "🚀"}
{"type": "graphic", "id": "contacts", "color": "blue"}
```

`color` is one of `blue`, `brown`, `gray`, `green`, `lightgray`, `orange`, `pink`, `purple`, `red` and `yellow`, and appears only when set. An icon uploaded as an image reads as absent, like no icon. You can send an icon object back unchanged on a write.

## Capabilities and errors

| Tool | Capability |
| --- | --- |
| `tape-search` | `apps:read` or `records:read` |
| `tape-fetch` | Depends on `type`, see [Fetch types](#fetch-types) |
| `tape-get-apps` | `apps:read` |
| `tape-get-workspaces` | `workspaces:read` |
| `tape-get-users` | `organization:read` |
| `tape-query-records` | `records:read`, and `apps:read` only to explain `unresolved_fields` |
| `tape-list-shared-records` | `records:read` |

Over a sign-in, a missing capability returns HTTP `403` with `insufficient_scope`, so your client can ask you to approve it. Without a credential, the call fails with HTTP `401` before the tool runs.

A token limited to selected workspaces and apps behaves differently per tool. `tape-search` and `tape-list-shared-records` narrow the results without saying so. `tape-get-apps` returns a shorter list. Naming something outside the selection returns "not found, or outside this token's content selection", which Tape also answers for an ID that doesn't exist. Retrying won't help. A person has to widen the selection in Tape, or use a token with access to all content.

Other errors name their cause.

-   `the Tape API refused this credential` for HTTP `401`, followed by Tape's reason. An OAuth token that is no longer active asks you to reconnect Tape in your MCP client.
-   `the Tape API refused the request` for `403`, followed by Tape's reason, which names a missing capability.
-   A record or app you may not read answers that it exists but your access doesn't allow this call.
-   `not found` for `404`, with the IDs the call named. Check each ID and that the item still exists.
-   `Tape API rate limit exceeded` for `429`, with the seconds to wait when Tape sends them. See [Rate limits](https://developers.tapeapp.com/docs/mcp/rate-limits).
-   `the Tape API rejected the request` for any other refusal, followed by Tape's reason. A personal access token that is wrong, revoked or expired gets this answer too.
-   `Tape failed while handling this request` or `the Tape API could not be reached` for a problem on Tape's side.

## Next steps

[

Search and read information

what the assistant can find and read.

](https://developers.tapeapp.com/docs/mcp/tools-search)[

Create and update records

write field values once you know their shape.

](https://developers.tapeapp.com/docs/mcp/tools-records-reference)[

Work together in Tape

read and add comments on a record.

](https://developers.tapeapp.com/docs/mcp/tools-comments-reference)[

Rate limits

keep searches within your budget.

](https://developers.tapeapp.com/docs/mcp/rate-limits)
