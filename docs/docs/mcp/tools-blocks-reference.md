# Build dashboards, forms and record layouts: technical reference

> Arguments, commands, results, block types and limits of the tools that build dashboards, forms and record layouts with the Tape MCP Server.

Find the arguments, commands, results and limits of the tools on [Build dashboards, forms and record layouts](https://developers.tapeapp.com/docs/mcp/tools-blocks).

The examples on this page show tool arguments as JSON, exactly as the tools take them. Each ran against a test organization, and each result is the one Tape returned.

These tools are in beta, so details can still change. See [Changes during the beta](#changes-during-the-beta).

## Read blocks

`tape-fetch` with `type` `app_blocks`, `record_layout` or `block_spec` (beta)

Reads the blocks of a dashboard, a form or a record layout, or the grammar they follow. Read the blocks before you change them, so you know the block IDs, their versions and the look of the blocks around your change.

| `type` | Send | Returns |
| --- | --- | --- |
| `app_blocks` | `id`, the ID of a dashboard or form app | `app_type`, `root_block` with all blocks below it, and `system_blocks`. A form also returns its `form` settings. `root_block` is `null` while the dashboard or form has no blocks. |
| `app_blocks` | `id`, the ID of a database app | `record_layouts`, the app's record layouts, and `default_record_layout_id`. |
| `record_layout` | `record_layout_id`, and `platform` (`desktop`, the default, or `mobile`) | The layout with its `icon` and `settings`, and the `root_block` and `system_blocks` of the tree you chose. |
| `block_spec` | Nothing, or `block_type` | The block grammar, or one block type's full schema. |

Every block comes back as `block_id`, `type`, its settings under a key named like its type, `version`, `rules` and, on a container, `children`. A block that breaks a rule of the API also carries `validation_issues`.

```json
{
  "type": "app_blocks",
  "app_blocks": {
    "app_id": 90231,
    "app_type": "database",
    "record_layouts": [
      {
        "record_layout_id": "261cd1cb-bae2-4069-9537-df008680c897",
        "name": null,
        "is_main": true,
        "is_default": true,
        "position": 0,
        "mobile_layout_mode": "auto",
        "root_block_ids": {
          "desktop": "cc587614-4857-4379-a3d9-a1f2ed121b67",
          "mobile": "6da887b9-c44d-4ecd-908f-b19455166f15"
        }
      }
    ],
    "default_record_layout_id": "261cd1cb-bae2-4069-9537-df008680c897"
  }
}
```

**Good to know:**

-   **`app_blocks` on a database app creates its main layout if it has none,** as opening the app in Tape does.
-   **`default_record_layout_id` is the layout you open.** A layout assigned to you wins over the app's default. The app's own default is the layout with `is_default: true`.
-   **Read the block grammar before you build.** It's the MCP resource `tape://docs/block-spec`, and `tape://docs/block-spec/{type}` for one type. A client that can't read resources uses `tape-fetch` with `type: "block_spec"`. The grammar holds every type with its placement, a layout guide, advice, rich text, rules, limits and examples. The entry of a root type (`dashboard`, `form`, `record_layout`) also holds recipes for a whole dashboard, form or record layout.
-   **The grammar states the defaults.** The entry of each type lists what a style key left unset shows, and what a new block is stored with. Send a style key only to differ from that. A dashboard, form or record layout left on its defaults looks like one created in the Tape app.

## Create a dashboard or form

`tape-create-app` with `type` `dashboard` or `form` (beta)

Creates one dashboard app or form app in a workspace, optionally with its first blocks. A dashboard shows blocks such as headings, text and reports. The submissions of a form create records in one database app, its data source. Neither holds records or fields itself. The same tool creates a database app when `type` is `database` or left out, see [Manage databases and views](https://developers.tapeapp.com/docs/mcp/tools-databases-reference).

**Example prompts:**

-   "Create a dashboard in the Projects workspace with the number of projects, the total budget and a bar chart of projects by status"
-   "Build a form for new project requests that creates records in the Projects database"

**Arguments:**

| Argument | What it does |
| --- | --- |
| `workspace_id` | Required. The workspace to create the app in, from `tape-get-workspaces` or the `workspace_id` of any app from `tape-get-apps`. Workspace IDs are not app IDs. |
| `type` | `database` (the default), `dashboard` (beta) or `form` (beta). |
| `name` | Required. The app's name as people see it. Tape refuses a blank or too long name and doesn't shorten it. |
| `description` | What the app is for. Tape refuses a description that is too long. |
| `icon` | The app's icon, see [Icons](#icons). |
| `hide_name` | Whether the app hides its title (icon and name) while the workspace shows its apps as tabs. Defaults to `false` for a dashboard or form. Phones show the title in any case. |
| `hide_name_sidebar_navigation` | Whether the app hides its title while the workspace lists its apps in the sidebar. Defaults to `false`. Phones show the title in any case. |
| `form` | Required with `type: "form"`, refused otherwise. `data_source_app_id` (required) is the database app the form creates records in. `display_type` is `standard` (the default, in a frame on a website) or `full_page`. `dynamic_height` (default `false`) makes the embedded form grow with its content. Other keys are refused. |
| `children` | Dashboard and form only. The first blocks, in order, in the [block grammar](#block-types). |

This call creates a dashboard with a gray intro line, two framed numbers side by side and a bar chart below them:

```json
{
  "workspace_id": 22693,
  "type": "dashboard",
  "name": "Project overview",
  "children": [
    {
      "type": "text",
      "text": {
        "rich_text": [{ "type": "text", "text": { "content": "All projects and where they stand." } }],
        "style": { "color": "gray" }
      }
    },
    {
      "type": "column_list",
      "column_list": {},
      "children": [
        {
          "type": "column",
          "column": {},
          "children": [
            {
              "type": "report",
              "key": "count",
              "report": {
                "report_type": "number",
                "app_id": 90231,
                "aggregation": "count",
                "title": [{ "type": "text", "text": { "content": "Projects" } }],
                "style": { "border": "soft", "title_size": "small" }
              }
            }
          ]
        },
        {
          "type": "column",
          "column": {},
          "children": [
            {
              "type": "report",
              "report": {
                "report_type": "number",
                "app_id": 90231,
                "field_id": 964994,
                "aggregation": "sum",
                "title": [{ "type": "text", "text": { "content": "Total budget" } }],
                "style": { "border": "soft", "title_size": "small" }
              }
            }
          ]
        }
      ]
    },
    {
      "type": "report",
      "key": "by_status",
      "report": {
        "report_type": "bar_chart",
        "app_id": 90231,
        "field_id": 964995,
        "aggregation": "count",
        "group_by_field_id": 964993,
        "title": [{ "type": "text", "text": { "content": "Projects by status" } }]
      }
    }
  ]
}
```

**Returns** the app with `hide_name`, `hide_name_sidebar_navigation` and its `root_block_id`, the parent for later `tape-update-blocks` creates. A form also returns its `form` settings (`data_source_app_id`, `display_type`, `submission_access_level`, `dynamic_height`). `block_ids_by_key` lists the ID of every block you gave a `key`, when you sent `children`.

```json
{
  "app": {
    "app_id": 90233,
    "name": "Project overview",
    "slug": "project-overview",
    "type": "dashboard",
    "workspace_id": 22693,
    "workspace_name": "Projects",
    "hide_name": false,
    "hide_name_sidebar_navigation": false,
    "root_block_id": "6ac54bab-d058-4b3d-8383-525a3c67fe37"
  },
  "block_ids_by_key": {
    "count": "85175e51-bb69-4e77-be8f-1970444d658e",
    "by_status": "46eb2ee3-d169-47fd-a2b8-f205c03aa4a6"
  }
}
```

This call creates a form with an intro, a required name field, the budget field and a new field for the project goal:

```json
{
  "workspace_id": 22693,
  "type": "form",
  "name": "New project request",
  "form": { "data_source_app_id": 90231, "display_type": "standard" },
  "children": [
    {
      "type": "text",
      "text": {
        "rich_text": [{ "type": "text", "text": { "content": "Tell us about the project. We reply within two days." } }]
      }
    },
    { "type": "field", "key": "name", "field": { "field_id": 964995, "display": "required" } },
    { "type": "field", "field": { "field_id": 964994 } },
    {
      "type": "field",
      "field": { "create": { "field_type": "multi_text", "config": { "label": "Goal" } } }
    }
  ]
}
```

```json
{
  "app": {
    "app_id": 90236,
    "name": "New project request",
    "slug": "new-project-request",
    "type": "form",
    "workspace_id": 22693,
    "workspace_name": "Projects",
    "hide_name": false,
    "hide_name_sidebar_navigation": false,
    "root_block_id": "40633c44-1882-4dcd-8026-d92063b30122",
    "form": {
      "data_source_app_id": 90231,
      "display_type": "standard",
      "submission_access_level": "no_access",
      "dynamic_height": false
    }
  },
  "block_ids_by_key": {
    "name": "606d8fd4-15f2-4d66-86c5-2d8d77f3d768"
  }
}
```

**Good to know:**

-   **You need the right role in the workspace.** Tape creates the app only if you're a member of the workspace, directly or through a group, and hold the role the workspace requires for changing apps.
-   **The form's data source is set here, once.** Everyone who can open the form can create records in that database app. You need full access to it. No tool changes it afterwards. A person changes it in the Tape app, or a request to the [API](https://developers.tapeapp.com/docs/api/resource/app#update-an-app) does.
-   **`submission_access_level` is refused by name.** It decides what people may do with the record they submitted, which is decided in the Tape app or through the API. A new form gives submitters no access to the record they submitted.
-   **Tape adds the submit button.** Put the data source's field blocks in `children`.
-   **A field block with `create` adds a permanent field to the data source.** No tool here deletes a field.
-   **Arguments that don't fit the type are refused.** `form` and `children` need `type` `dashboard` or `form`. `record_name`, `record_icon` and `fields` belong to a database. A dashboard takes no `form`. The error names the arguments and nothing is created.
-   **An argument the tool doesn't declare is refused by name,** for example `position` or `item_name`.
-   **Not idempotent, and there is no undo.** Two identical calls create two apps, and no tool deletes an app. An app created in the wrong workspace stays there until a person deletes it in Tape. If a call fails or times out, check with `tape-get-apps` before you retry.
-   **All or nothing.** If any part of the call is refused, nothing is created.
-   **Give a block a `key`** to find its new ID in `block_ids_by_key`.

## Change a dashboard or form

`tape-update-app` (beta for dashboards and forms)

Changes the name, description, icon and title settings of a dashboard, a form or a database app, and a form's display settings. To change the blocks, use `tape-update-blocks`. The same tool changes a database app's record name, record icon and fields, see [Manage databases and views](https://developers.tapeapp.com/docs/mcp/tools-databases-reference).

**Example prompts:**

-   "Rename the dashboard to 'Project overview'"
-   "Show the project request form as a full page"

**Arguments:**

| Argument | What it does |
| --- | --- |
| `app_id` | Required. The app to change, from `tape-get-apps`, `tape-search` or `tape-fetch`. |
| `name` | The new name. It can't be cleared, so `null` is refused. |
| `description` | What the app is for. `null` clears it, and it then reads back as `""`. |
| `icon` | The new icon, see [Icons](#icons). It can't be cleared, so `null` is refused. |
| `hide_name`, `hide_name_sidebar_navigation` | The title settings, as in `tape-create-app`. |
| `form` | Form apps only, refused on any other app with nothing applied. `display_type` (`standard` or `full_page`) and `dynamic_height`. Members you leave out keep their value. Other keys are refused. |

```json
{
  "app_id": 90236,
  "form": { "display_type": "full_page" }
}
```

**Returns** the app after the write, with the same settings `tape-create-app` returns.

```json
{
  "app": {
    "app_id": 90236,
    "name": "New project request",
    "slug": "new-project-request",
    "type": "form",
    "workspace_id": 22693,
    "workspace_name": "Projects",
    "hide_name": false,
    "hide_name_sidebar_navigation": false,
    "root_block_id": "40633c44-1882-4dcd-8026-d92063b30122",
    "form": {
      "data_source_app_id": 90231,
      "display_type": "full_page",
      "submission_access_level": "no_access",
      "dynamic_height": false
    }
  }
}
```

**Good to know:**

-   **Only what you send changes, and it overwrites the stored value with no undo.** Read the app first with `tape-fetch` and `type: "app"` to keep what you might want to restore.
-   **It never changes a form's data source or what people who submit it may do with their record.** `data_source_app_id` and `submission_access_level` in `form` are refused by name. Both are changed in the Tape app or through the API.
-   **`record_name`, `record_icon` and `fields` are refused on a dashboard or form.**
-   **A call that changes nothing is refused.** Send at least one argument besides `app_id`. An empty `form` object is not a change.
-   **All or nothing.** If any part is refused, nothing is applied.

## Change blocks

`tape-update-blocks` (beta)

Runs a list of block commands on one dashboard, one form or one tree of a record layout, as one change. The commands are `create`, `update`, `move`, `delete` and `restore`. They run in order. If Tape refuses one command, it applies none.

**Example prompts:**

-   "Add a heading above the status chart"
-   "Turn the bar chart into a doughnut chart"
-   "Remove the intro text from the dashboard"

### Choose where the blocks are

Send exactly one of `app_id` and `record_layout_id`.

| Blocks of a | Address it with | Read it with | Blocks Tape manages |
| --- | --- | --- | --- |
| Dashboard | `app_id` of the dashboard app | `tape-fetch` with `type: "app_blocks"` and the app ID | None |
| Form | `app_id` of the form app | `tape-fetch` with `type: "app_blocks"` and the app ID | The submit button, named in the root's `submit_button_block_id` |
| Record layout | `record_layout_id` and `platform` (`desktop`, the default, or `mobile`) | `tape-fetch` with `type: "record_layout"`, `record_layout_id` and `platform` | The tree's references block, named in the root's `references_block_id` |

-   **A database app holds no blocks itself.** They live in its record layouts. Tape refuses an `app_id` of a database app and points you to its record layouts.
-   **`platform` goes only with `record_layout_id`.** A dashboard or form has one tree, so Tape refuses `platform` with `app_id`.
-   **Each record layout has two trees.** The `desktop` tree and the `mobile` tree accept the same blocks, except the details panel, which sits only in the `desktop` tree. Phones show the `mobile` tree when the layout's `mobile_layout_mode` is `custom` and that tree holds blocks. Otherwise phones show the `desktop` tree, adapted for a small screen.
-   **Each tree has a root block.** Its type is `dashboard`, `form` or `record_layout`. You can read and update the root, which holds the settings of the whole tree. You can't create, move or delete it.

### Send commands

Every command has the form `{"type": "<kind>", "<kind>": {…}}`. Tape refuses an unknown key by name. A flattened command such as `{"type": "create", "parent": …}` is refused.

This call adds a heading after the row of numbers, turns the chart into a doughnut chart and deletes the intro text. The update and the delete only apply if the blocks are still at the version read before:

```json
{
  "app_id": 90233,
  "commands": [
    {
      "type": "create",
      "create": {
        "parent": { "block_id": "6ac54bab-d058-4b3d-8383-525a3c67fe37" },
        "position": { "type": "after_block", "after_block": { "block_id": "12085aea-6104-442c-ad52-e89b178a7313" } },
        "children": [
          {
            "type": "heading_2",
            "key": "status_heading",
            "heading_2": { "rich_text": [{ "type": "text", "text": { "content": "By status" } }] }
          }
        ]
      }
    },
    {
      "type": "update",
      "update": {
        "block": { "block_id": "46eb2ee3-d169-47fd-a2b8-f205c03aa4a6" },
        "if_version": 2,
        "report": { "report_type": "doughnut_chart" }
      }
    },
    {
      "type": "delete",
      "delete": {
        "block": { "block_id": "d4c213e9-04f7-47d6-b4b2-517fafbe06f8" },
        "if_version": 2
      }
    }
  ]
}
```

```json
{
  "results": [
    { "type": "create", "block_ids": ["a89019cc-a568-43e1-91b0-e536828e1a6f"] },
    { "type": "update", "block_id": "46eb2ee3-d169-47fd-a2b8-f205c03aa4a6", "version": 3 },
    {
      "type": "delete",
      "block_id": "d4c213e9-04f7-47d6-b4b2-517fafbe06f8",
      "parent_block_id": "6ac54bab-d058-4b3d-8383-525a3c67fe37",
      "position": { "type": "start" }
    }
  ],
  "block_ids_by_key": {
    "status_heading": "a89019cc-a568-43e1-91b0-e536828e1a6f"
  }
}
```

| Command | Takes | What it does |
| --- | --- | --- |
| `create` | `parent`, `children`, optional `position` | Creates blocks under the parent. Each block is `{"type", "<type>": {…}, "key"?, "rules"?, "children"?}`, and children can nest. |
| `update` | `block`, optional `if_version`, the settings under the block's type key, optional `rules`, optional `type` | Changes the settings you send. `type`, when you send it, must be the block's type. A block never changes its type. |
| `move` | `block`, `parent`, optional `position`, optional `if_version` | Moves a block with its children to another place in the same tree. A block can't move into itself or into a block inside it. |
| `delete` | `block`, optional `if_version` | Removes a block with all its children. |
| `restore` | `block`, optional `position` | Brings a deleted block back with its children under its old parent. It takes no `if_version`. |

**Reference a block** in one of three ways:

-   `{"block_id": "<id>"}` names an existing block of this tree.
-   `{"key": "<key>"}` names a block that an earlier `create` in the same call created with that `key`. A later command can't be named. Each `key` is used once per call.
-   `{"field_id": <id>}` names the block of that field in this tree, as the earlier commands left it. If the field has more than one block, Tape asks for the `block_id`.

`parent` and the `block` of a `restore` take only `block_id` or `key`. A field block holds no children, and a `field_id` names a live block, not a deleted one.

**Set a position** with `{"type": "start"}`, `{"type": "end"}` or `{"type": "after_block", "after_block": <reference>}`. The named block must be a child of the same parent. Without a position, a block goes to the end.

**Update rules:**

-   A setting you leave out keeps its value.
-   `null` clears a setting.
-   Nested objects such as `style` merge key by key.
-   Lists, icons, rich text and `rules` are replaced whole.
-   Writing back settings you read changes nothing.

**Avoid overwriting someone's edit with `if_version`.** The last write wins unless you send it. Read the version fresh with `tape-fetch`. Tape compares it with the block's version when the call starts. If the block changed since your read, Tape refuses the whole call with a conflict error (HTTP `409`) and applies nothing. Read the blocks again and resend the call with the new versions. A block's version also rises when a block directly inside it is created, moved in or out, deleted or restored, and when Tape rebalances its column width, so read again before you reuse a version. An edit inside a child doesn't raise it. To delete a container only if nothing in it changed, delete the blocks inside it in the same call too, each with its `if_version`. A block created in the same call takes no `if_version`.

### Delete and restore

-   **A delete removes the block with all its children.** Its result holds the `block_id`, the `parent_block_id` and the `position` a `restore` needs. No read lists deleted blocks, so keep the delete result.
-   **A restore with that `position` puts the block back where it was.** Without one, the block goes to the end of its parent.

```json
{
  "app_id": 90233,
  "commands": [
    {
      "type": "restore",
      "restore": {
        "block": { "block_id": "d4c213e9-04f7-47d6-b4b2-517fafbe06f8" },
        "position": { "type": "start" }
      }
    }
  ]
}
```

```json
{
  "results": [{ "type": "restore", "block_id": "d4c213e9-04f7-47d6-b4b2-517fafbe06f8", "version": 4 }],
  "block_ids_by_key": {}
}
```

-   **Restore several blocks in the reverse order you deleted them,** the last deleted first, so each position names a block that is back already.
-   **Restoring a block that isn't deleted changes nothing**, so a retry is safe. Deleting a block that is already deleted changes nothing too.
-   **A restore can be refused.** Tape refuses it while the parent is deleted, so restore the parent first. Tape also refuses it when the block named in `after_block` was deleted or moved since, so restore without a position. And Tape refuses it when the restored blocks would break a placement rule or a limit. Every block below a restored block is checked as if it were new.
-   **Column widths are reset.** A restored column makes every column of its list take an equal share.
-   **A deleted block can't be changed or moved.** Restore it first.
-   **The Tape MCP Server refuses to delete a block it couldn't restore.** That is a callout, a report that ignores record permissions, and any block that holds one of them. See [Access-widening guard](#access-widening-guard). A person deletes them in the Tape app.
-   **Deleting a field block removes it from this form or record layout only.** The field and its values remain.

### Field blocks

A field block shows one field of the record. On a form it's a field of the form's data source. On a record layout it's a field of the layout's app. Dashboards hold no field blocks.

-   **Name an existing field** with `{"type": "field", "field": {"field_id": <id>}}`.
-   **Create the field with its block** with `{"type": "field", "field": {"create": {"field_type": "<type>", "config": {…}}}}`. A form creates the field in its data source, a record layout in its app. The `create` result lists the new `field_ids`. No tool deletes that field, and a retried call adds a second one. Creating a field in a form needs full access to the data source.
-   **A form or tree holds one block per field.** To show a field somewhere else in it, `move` its block. A second block of the same field is refused.
-   **"Required in this form"** is the field block's `display: "required"`, not the field's `config.required`. `display` also takes `always_shown`, `hidden_if_empty`, `shown_after_creation`, `view_only` and `always_hidden`.
-   **The main record layout keeps a block for every field.** Tape refuses to delete a field block from its `desktop` tree. The `mobile` tree may leave fields out. A block whose field is gone can be deleted.
-   **Moving a field block in the main layout can reorder the app's fields.** Where the new record experience is on for everyone, the order of the field blocks in the `desktop` tree of the main layout is the app's field order. Other layouts and the `mobile` tree never change the field order.

### Reports

A report is a number, a chart or a list computed over a database app. Reports sit on dashboards only.

-   **`report_type`** is `number`, `pie_chart`, `doughnut_chart`, `bar_chart`, `line_chart` or `list`.
-   **`app_id`** is the database app the report reads. **`view_id`** narrows it to a team view of that app. A private view is refused. Without a view, the report reads every record of the database app the viewer may see.
-   **Each viewer's report counts only the records that person may see.** So two people can see different numbers in the same report. A report that ignores record permissions is set in the Tape app or through the [API](https://developers.tapeapp.com/docs/api/resource/block/batch-update-blocks), never with these tools.
-   **A report shows grouped aggregates of an app's records,** a `list` report too. It shows no single record. No block embeds a view's records.
-   **A `count` report without `field_id` reads the app's primary field.** That holds for a chart or a list too. Every other aggregation needs a `field_id`.
-   **A chart or a list needs `group_by_field_id`.** It's the field the records are grouped by.
-   **Settings you leave out take what the Tape app gives a new report.** That includes a medium title and the default height of the report's type. A report grouped by a field orders its groups as the Tape app does for that field's type, unless you send `group_sorting`.
-   **Reports can only use database apps of your organization that you can see.**

### What Tape refuses and doesn't clean up

Tape cleans up nothing for you, with two exceptions. It rebalances column widths and keeps the details panel as the last block of the root. Tape refuses a write that would do one of these things:

-   Leave a column list with fewer than two columns.
-   Leave a column with no blocks. To lay out blocks in rows, for example two per row, create one column list per row and move the blocks into its columns, all in one call.
-   Create, move or delete a root or a system block. The root, a form's submit button and a record layout's references block can be read and updated only.
-   Delete a field block from the `desktop` tree of the main record layout.
-   Add a second block of the same field to one form or tree.
-   Put a block where its type may not sit, for example a report in a form.
-   Create, move, restore or delete a callout.
-   Create, restore or delete a report that ignores record permissions, or set a report to ignore them, see [Access-widening guard](#access-widening-guard).

**Returns** one result per command and `block_ids_by_key`, never a full block:

-   `create` returns `block_ids` (the blocks created directly under the parent, in order) and `field_ids` when it created fields.
-   `update`, `move` and `restore` return `block_id` and `version`.
-   `delete` returns `block_id`, `parent_block_id` and `position`, the exact shape a `restore` takes.
-   `block_ids_by_key` maps every `key` to the ID of its new block.

The results show blocks as they are after the whole call.

**Good to know:**

-   **This is the only tool that deletes, and it deletes only blocks.** The tool is marked destructive. An `update` replaces what it touches.
-   **Read the blocks first** with `tape-fetch` and `type: "app_blocks"` or `type: "record_layout"`, so you know the block IDs, versions and what you're about to change.
-   **Send related changes as one call** and make the smallest edit. Don't read again to check a call that succeeded.
-   **There's no dry run.** After a timeout, read the blocks back before you retry. A retried `create` adds the blocks again.
-   **A refused call names what to fix.** The error names the command and the setting, and says which values are allowed.
-   **A "not found" can mean that a report's source app is outside what your token reaches**, not that the block is missing.
-   **Embeds and images load their URL in every viewer's browser.**
-   **A change of blocks fires webhooks.** It counts as a change of the app and fires the app's [`app.update` webhook](https://developers.tapeapp.com/docs/api/resource/webhook). The payload doesn't say what changed, several changes can arrive as one call, and in rare cases a change isn't reported. The tools that change apps and blocks take no `silent`, `no_webhook` or `no_workflow`.
-   **Stored blocks that break a rule** come back with `validation_issues`. A write may never make a block worse. Blocks a write doesn't touch never block it.

## Create or change a record layout

`tape-update-record-layout` (beta)

Creates a record layout of a database app, changes a layout's name, icon, position and settings, or makes one layout the app's default. Each call does one of the three. A record layout decides how a record of that database looks when it opens. Its blocks are changed with `tape-update-blocks`.

**Example prompts:**

-   "Create a compact layout for projects with name and status side by side"
-   "Make the compact layout the default for this app"

### Choose a layout

`tape-fetch` with `type: "app_blocks"` on a database app lists its layouts, see [Read blocks](#read-blocks).

The **main layout** (`is_main: true`) holds a block for every field, and each block follows its field. It can't be renamed. The **default layout** is the one every record of the database opens with, except for people a layout is assigned to.

### Who sees a layout

These tools create layouts and set the default. Assigning and pinning a layout happens in the Tape app or through the [API](https://developers.tapeapp.com/docs/api/resource/record-layout#assignments-and-pins):

-   **People.** The layout applies to the person it's assigned to, before any other.
-   **User groups.** It applies to members whose main group it is. Other groups of a member don't count.
-   **Guests and visitors.** Guests of your organization and visitors of a shared record can each get their own layout.
-   **Everyone else** gets the default layout.
-   **Pinned layouts** are offered to every member in the layout switcher of a record.

A layout decides what people see, not what they can access.

### Create a layout

Send `app_id` and `name`. You can add `icon`, `settings`, `mobile_layout_mode` and `children`, the first blocks of the `desktop` tree. Tape adds both roots and the references block of each tree. The new layout goes after the app's last one. A new layout reaches no one until it's the default, or a person assigns or pins it, see [Who sees a layout](#who-sees-a-layout).

```json
{
  "app_id": 90231,
  "name": "Compact",
  "icon": "📋",
  "settings": { "record_width": "wide", "activity": false },
  "children": [
    {
      "type": "column_list",
      "column_list": { "style": { "column_wrap": "no_wrap" } },
      "children": [
        {
          "type": "column",
          "column": { "style": { "width_ratio": 0.667 } },
          "children": [{ "type": "field", "field": { "field_id": 964995 } }]
        },
        {
          "type": "column",
          "column": { "style": { "width_ratio": 0.333 } },
          "children": [{ "type": "field", "key": "status", "field": { "field_id": 964993 } }]
        }
      ]
    },
    {
      "type": "section",
      "section": { "title": [{ "type": "text", "text": { "content": "Money" } }] },
      "children": [{ "type": "field", "field": { "field_id": 964994 } }]
    }
  ]
}
```

```json
{
  "record_layout": {
    "record_layout_id": "a8c81553-75b2-4afe-a3ee-e4d2de7626fb",
    "name": "Compact",
    "is_main": false,
    "is_default": false,
    "position": 1,
    "mobile_layout_mode": "auto",
    "root_block_ids": {
      "desktop": "640b4023-dec3-4382-928c-a99aaee99e39",
      "mobile": "306d5d8e-3b38-4565-aecf-ead79da7b0f3"
    }
  },
  "block_ids_by_key": {
    "status": "c448fb0a-30f4-4c9f-9c4a-9c3b3a8b73ae"
  }
}
```

### Change a layout

Send `record_layout_id` and at least one of `name`, `icon`, `position`, `settings` and `mobile_layout_mode`. An empty `settings` object is not a change. Settings you leave out keep their value.

```json
{
  "record_layout_id": "a8c81553-75b2-4afe-a3ee-e4d2de7626fb",
  "settings": { "comments": false },
  "mobile_layout_mode": "custom"
}
```

### Make a layout the default

Send `record_layout_id` and `make_default: true`, nothing else. This changes how every record of the database app opens for everyone, except people a layout is assigned to. The way back is making the previous default the default again, so note it first.

```json
{
  "record_layout_id": "a8c81553-75b2-4afe-a3ee-e4d2de7626fb",
  "make_default": true
}
```

**Arguments:**

| Argument | What it does |
| --- | --- |
| `app_id` | The database app to create a layout on. Only for a create. |
| `record_layout_id` | The layout to change or make the default, from `tape-fetch` with `type: "app_blocks"`. |
| `name` | The layout's name. Required with `app_id`. The main layout can't be renamed. |
| `icon` | One emoji. On a change, `null` removes it and leaving it out keeps it. |
| `position` | Where the layout sits among the app's layouts, lower first. Only with `record_layout_id`. Tape refuses a position another layout holds and doesn't swap them. |
| `settings` | The layout settings below. Unknown keys are refused by name. |
| `mobile_layout_mode` | How the layout looks on a phone. `auto` (the default) adapts the `desktop` tree. `keep_styles` adapts it and keeps its field styles. `custom` shows the `mobile` tree once it holds blocks. |
| `children` | The first blocks of a new layout's `desktop` tree, in order. Only with `app_id`. Leave it out for an empty layout. |
| `make_default` | `true` makes the layout the default. Only with `record_layout_id` and no other argument. |

**Settings:**

| Setting | Values | Default on a new layout |
| --- | --- | --- |
| `record_width` | `default`, `wide`, `extra_wide`. How wide a record opens. | `default` |
| `page_width` | `medium`, `full`. The width of the content. | `full` |
| `small_text` | Boolean. Whether the record uses the smaller text size. | `true` |
| `comments` | Boolean. Whether the record shows its comments. | `true` |
| `activity` | Boolean. Whether the record shows its activity. | `true` |
| `references_display` | `always_shown`, `shown_after_creation`, `off`. When the section listing the records that point at this one is shown. | `shown_after_creation` |
| `templates` | Boolean. Whether creating a record with this layout offers the database's record templates. | `true` |
| `floating_table_of_contents` | An object with `show`, `include_tabs` and `include_questions`. A table of contents at the right edge of the record, listing its headings, toggle headings and sections. `include_tabs` adds the tabs and the headings inside them. `include_questions` adds the field and reference blocks whose `label_position` is `top` and whose `label_size` ends in `_question`. A switch you leave out keeps its value. | `show: false`, `include_tabs: true`, `include_questions: false` |

Comments and activity are settings of the layout, not blocks.

**Returns** the layout with `record_layout_id`, `name`, `is_main`, `is_default`, `position`, `mobile_layout_mode` and `root_block_ids`. A create that sent `children` also returns `block_ids_by_key`. Read the settings and trees with `tape-fetch` and `type: "record_layout"`.

**Good to know:**

-   **One change per call.** Tape refuses both `app_id` and `record_layout_id` in one call, `children` with `record_layout_id`, `position` with `app_id`, and `make_default` with any other argument. Creating a layout and making it the default are two calls. Nothing changes when a call is refused.
-   **An unknown argument is refused by name,** and nothing is done.
-   **Not idempotent.** A retried create makes a second layout. A field block with `create` in `children` adds a field to the app, and a retry adds it again.
-   **No tool deletes a layout, assigns it or pins it.** A person does that in the Tape app, or a request to the [API](https://developers.tapeapp.com/docs/api/resource/record-layout) does.
-   **To change the blocks of a layout**, use `tape-update-blocks` with its `record_layout_id`. This call adds a details panel to the `desktop` tree and moves the budget field into it:

```json
{
  "record_layout_id": "a8c81553-75b2-4afe-a3ee-e4d2de7626fb",
  "commands": [
    {
      "type": "create",
      "create": {
        "parent": { "block_id": "640b4023-dec3-4382-928c-a99aaee99e39" },
        "children": [{ "type": "details_panel", "key": "panel", "details_panel": {} }]
      }
    },
    {
      "type": "move",
      "move": {
        "block": { "field_id": 964994 },
        "parent": { "key": "panel" }
      }
    }
  ]
}
```

## Block types

These block types can be created with `tape-update-blocks`, in `children` of `tape-create-app`, and in `children` of `tape-update-record-layout`:

| Block type | What it is | Dashboard | Form | Record layout |
| --- | --- | --- | --- | --- |
| `text` | A paragraph of rich text. | Yes | Yes | Yes |
| `heading_1` to `heading_4` | Headings, from the largest to the smallest. They hold no blocks. | Yes | Yes | Yes |
| `toggle` | A title with a triangle that shows or hides the blocks inside it. With `style.heading` the title is a heading (a toggle heading), without it a toggle list. | Yes | Yes | Yes |
| `section` | A title with an optional icon and a chevron that shows or hides the blocks inside it. A section never sits inside another section. | Yes | Yes | Yes |
| `bulleted_list_item`, `numbered_list_item` | A line of text with a bullet or a number, which can hold blocks. Items that follow one another form a list. Tape draws the bullet and counts the number. | Yes | Yes | Yes |
| `box` | A framed container. | Yes | Yes | Yes |
| `group` | A container that keeps blocks together. A group never sits inside another group. | Yes | Yes | Yes |
| `column_list`, `column` | A row of at least two columns. A `column` sits only in a column list and holds at least one block. | Yes | Yes | Yes |
| `tabs`, `tab` | A set of tabs. `tabs` holds `tab` blocks only, at least one. A `tab` has a `title`, a `description` and an icon. | Yes | Yes | Yes |
| `divider` | A horizontal line. | Yes | Yes | Yes |
| `table_of_contents` | Lists the headings, toggle headings, sections and tabs of the dashboard, form or record layout it sits in, each linking to its place. `style.include_tabs: false` leaves out the tabs and the headings inside them. `style.include_questions` also lists field and reference blocks whose `label_position` is `top` and whose `label_size` ends in `_question`, and is on by default in a form. Headings inside a toggle, a list item or the details panel aren't listed. | Yes | Yes | Yes |
| `image` | A picture from an `https` URL or an uploaded file, with a caption and an optional link. | Yes | Yes | Yes |
| `embed` | A web page from an `http` or `https` URL. | Yes | Yes | Yes |
| `link` | A link to a web page, an app or a record. | Yes | Yes | Yes |
| `app_link` | A card that links to an app or one of its records. | Yes | Yes | Yes |
| `report` | A number, chart or list over a database app. | Yes | No | No |
| `field` | A field of the record, or of the form's data source. | No | Yes | Yes |
| `reference` | The records of another database that refer to the record through one relation field. | No | No | Yes |
| `references` | The records of other apps that refer to the record, grouped into sections. | No | No | Yes |
| `details_panel` | Blocks shown beside the record. `desktop` tree only, as the last block of the root, at most one. | No | No | Yes |

Tape manages the roots (`dashboard`, `form`, `record_layout`), a form's `submit_button` and the references block of each layout tree. **Callouts** (`callout`) are created only in the Tape app. You can read a callout, change its style and rules, and create, change, move and delete the blocks inside it. You can't create, move, restore or delete a callout here.

**An image** takes its picture under `image.image`. Send `{"type": "external", "external": {"url": "https://…"}}` for a picture on the web, or `{"type": "file_upload", "file_upload": {"id": "temporary-file-…"}}` for a file you uploaded with [`tape-create-file-upload`](https://developers.tapeapp.com/docs/mcp/tools-files-reference#upload-a-file):

```json
{
  "type": "image",
  "image": {
    "image": { "type": "file_upload", "file_upload": { "id": "temporary-file-2041677" } }
  }
}
```

**A link** points at exactly one target, `url`, `app_id` or `record_id`. An `app_link` points at an `app_id` or a `record_id`. To move a link to another kind of target, clear the old one in the same update, for example `{"record_id": 345, "app_id": null}`. Sending only the new target is refused, because the block would name two.

**Spacing and style.** `style.spacing_bottom` sets the space below a block (`small`, `medium`, `large`, `extra_large`). `style.column_gap` sets the gap between the columns of a column list (`small`, `medium`, `large`). `style.default_column_gap` on the root block sets it for new column lists of that tree. `style.column_wrap: "no_wrap"` keeps a few short columns side by side on a phone. Colors are `default`, `gray`, `brown`, `orange`, `yellow`, `green`, `blue`, `purple`, `pink` and `red`, each also as a `_background` color. A setting that was never set isn't returned and follows Tape's default.

**Column widths.** Leave `style.width_ratio` out for equal columns. For unequal ones give every column one, for example `0.667` and `0.333` for 2:1. When you add columns to an existing list, give every new column a `width_ratio`, or none. With none, every column of the list takes an equal share, the existing ones too. A mix is refused. A column deleted or moved away passes its share to the remaining columns. A column moved into a list makes every column of that list take an equal share.

**Rich text.** Rich text is a list of items. A text item is `{"type": "text", "text": {"content": "…", "link": {"url": "…"}}, "annotations": {…}}`, with the annotations `bold`, `italic`, `strikethrough`, `underline`, `code` and `color`. A mention names a user, a user group, an app, a record or a date. Rich text is not Markdown, so `**` and `#` show as typed. Links in rich text use `http`, `https`, `mailto` or `tel`, or point to another block of the same dashboard, form or record layout.

**Rules.** `rules` show or hide a block depending on a field, the current user (by person, user group or role), whether the record is being created, and the device. Conditions can be grouped. A dashboard takes no field condition, and only a record layout can test whether the record is being created. Root blocks, column lists, columns and the details panel can't have rules. Rules change what people see, not what they can access. Rules with custom code are returned but can't be created or changed.

Read the full grammar, with every type, setting, placement rule and example, in the MCP resource `tape://docs/block-spec`. Don't guess a payload.

## Icons

-   **A dashboard or form** has an app icon, set with `icon` in `tape-create-app` or `tape-update-app`. It's an emoji, the ID of a Tape icon such as `contacts`, or `{"type": "graphic", "id": "contacts", "color": "blue"}` to give a Tape icon a color. The colors are `blue`, `brown`, `gray`, `green`, `lightgray`, `orange`, `pink`, `purple`, `red` and `yellow`. `tape-get-apps`, `tape-search` and `tape-fetch` read an app's icon back in that form, and you can send it back unchanged. An icon uploaded as an image reads back as no icon, so sending an icon replaces it, and no tool brings the old one back.
-   **A record layout's icon** is one emoji.
-   **Icons inside blocks** (tabs, sections, links, field blocks, report titles) take an emoji or a Tape icon object. An uploaded icon is accepted only unchanged.

## Access

-   **Capability.** `tape-update-blocks`, `tape-update-record-layout` and `tape-create-app` need `apps:edit`. `tape-update-app` needs `apps:read` and `apps:edit`. Reading blocks with `tape-fetch` needs `apps:read`. Reading the block grammar needs no capability.
-   **Credential.** A personal access token or an OAuth connection. Both act as a user.
-   **Full access on the app.** Reading blocks needs at least view access to the app. Changing its blocks or record layouts needs full access. An app you can't see answers like one that doesn't exist.
-   **Everything a write references must be visible to you.** A reference you can't see is refused like one that doesn't exist.
-   **Tokens limited to some content.** A personal access token limited to selected workspaces and apps must also select the other apps a write points at. Those are a form's data source, also for a field block that creates a field there. They are also the source and comparison apps of a report you set or restore. Otherwise Tape refuses the whole call as not found, and a retry won't help. Use a token whose selection includes those apps, or one with access to all content.
-   **Plans.** The Tape MCP Server is available on every plan. In Tape, reports, record layouts and rules are part of the Premium and Enterprise plans. See [Pricing](https://get.tapeapp.com/pricing/).

## Access-widening guard

Every write of `tape-update-blocks`, `tape-create-app` and `tape-update-app` runs with a guard, and so does creating a record layout with `tape-update-record-layout`. If a call would let more people see or add data, or delete what no restore brings back, Tape refuses all of it with the error code `dev_api_access_widening_rejected`. The guard refuses a call that:

-   Sets `ignore_record_permissions` on a report. Such a report counts every record it reads and shows the result to everyone who can see the report, whatever their own access.
-   Creates or restores a report that ignores record permissions, or changes what it reads or computes. A new title or a move passes.
-   Deletes such a report, or a block that holds one, because restoring it would be refused.
-   Deletes a callout, or a block that holds one, because no restore brings a callout back.
-   Sets a form's `submission_access_level` or changes a form's data source. The tools have no argument for these two, so they refuse such a call before the guard, with `Input validation error`.

These changes are made in the Tape app or through the API. The guard protects against a mistake of the model or a prompt injection. It is not a security boundary. A person holding the same token can send the same change to the REST API without the guard.

## Limits

-   **One MCP request is limited to 128 KB**, arguments included. Split a larger change into several calls.
-   **Tape limits the size of one write and of a dashboard, form or record layout.** There are limits on the new blocks per call, the commands and list entries per call, the blocks in one tree, the nesting depth, the record layouts per app and the characters per rich text item and URL. Tape refuses a call that goes past a limit, names the limit in the error and applies nothing.
-   **Writing an app, its blocks or its record layouts and reading all blocks count more against your rate limit than a plain call.** That holds for `tape-create-app`, `tape-update-app`, `tape-update-blocks` and every `tape-update-record-layout` call, and for `tape-fetch` with `type: "app_blocks"` or `type: "record_layout"`. Send related changes as one call, and don't read again to check a call that succeeded.

## What only the API offers

The MCP tools use the batch routes of the [Block](https://developers.tapeapp.com/docs/api/resource/block) and [Record layout](https://developers.tapeapp.com/docs/api/resource/record-layout) APIs. The API also offers:

-   **Single-block routes.** [Retrieve a block](https://developers.tapeapp.com/docs/api/resource/block/retrieve-a-block), [Retrieve block children](https://developers.tapeapp.com/docs/api/resource/block/retrieve-block-children), [Append block children](https://developers.tapeapp.com/docs/api/resource/block/append-block-children), [Update a block](https://developers.tapeapp.com/docs/api/resource/block/update-a-block), [Move a block](https://developers.tapeapp.com/docs/api/resource/block/move-a-block), [Delete a block](https://developers.tapeapp.com/docs/api/resource/block/delete-a-block) and [Restore a block](https://developers.tapeapp.com/docs/api/resource/block/restore-a-block).
-   **Deleting more than blocks.** [Delete a record layout](https://developers.tapeapp.com/docs/api/resource/record-layout/delete-a-record-layout), a [record](https://developers.tapeapp.com/docs/api/resource/record), an [app](https://developers.tapeapp.com/docs/api/resource/app#delete-an-app), or fields and options with [Update an app](https://developers.tapeapp.com/docs/api/resource/app#update-an-app). The API also deletes blocks the guard protects, such as callouts.
-   **Assignments and pins.** Decide who sees a layout with [Add assignments](https://developers.tapeapp.com/docs/api/resource/record-layout/add-assignments) and [Pin a record layout](https://developers.tapeapp.com/docs/api/resource/record-layout/pin-a-record-layout). See [Assignments and pins](https://developers.tapeapp.com/docs/api/resource/record-layout#assignments-and-pins).
-   **Reports that ignore record permissions.** A [report block](https://developers.tapeapp.com/docs/api/resource/block) takes `ignore_record_permissions` when the request doesn't set `reject_access_widening`.
-   **Changing a form's data source and what submitters may do with their record.** [Update an app](https://developers.tapeapp.com/docs/api/resource/app) takes `form.data_source_app_id` and `form.submission_access_level`.
-   **The guard as an option.** [Batch update blocks](https://developers.tapeapp.com/docs/api/resource/block/batch-update-blocks#query-parameters) takes `reject_access_widening`, which the Tape MCP Server turns on for every batch it sends.

## Changes during the beta

These tools are in beta. If the block format changes during the beta, the tools, the block grammar (`tape://docs/block-spec`) and this reference change together, and the change is listed here.

No changes yet.

## Next steps

[

Build dashboards, forms and record layouts

what you can build, and what stays in the Tape app.

](https://developers.tapeapp.com/docs/mcp/tools-blocks)[

Tape MCP Server

read the block grammar as an MCP resource.

](https://developers.tapeapp.com/docs/mcp/overview#resources)[

Manage databases and views

create the database a form or dashboard draws on.

](https://developers.tapeapp.com/docs/mcp/tools-databases)[

Work with files

upload a picture for an image block.

](https://developers.tapeapp.com/docs/mcp/tools-files)[

Block

the block object, every block type and where blocks may sit.

](https://developers.tapeapp.com/docs/api/resource/block)[

Record layout

the record layout object, assignments and pins.

](https://developers.tapeapp.com/docs/api/resource/record-layout)
