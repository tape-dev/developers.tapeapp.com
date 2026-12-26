# Manage databases and views: technical reference

> Details, example prompts and limits for the manage databases and views tools of the Tape MCP Server.

Find details, example prompts and limits for the tools on [Manage databases and views](https://developers.tapeapp.com/docs/mcp/tools-databases).

## Create a database

`tape-create-app` with `type: "database"`

Creates one database app (a table of records) in a workspace, optionally with its fields. `type` defaults to `database`, so a call without `type` creates a database. Dashboards and forms (beta) use the same tool, see [Build dashboards, forms and record layouts](https://developers.tapeapp.com/docs/mcp/tools-blocks). The tool needs `apps:edit`. It carries `destructiveHint: false`, because it only adds an app and overwrites nothing.

| Argument | Description |
| --- | --- |
| `workspace_id` | Required. The workspace to create the app in, from `tape-get-workspaces` or the `workspace_id` of any app. A workspace ID is not an app ID. |
| `type` | `database` (the default), `dashboard` (beta) or `form` (beta). |
| `name` | Required. The app's name as people see it, usually plural ("Tasks"). Tape refuses a blank or over-long name instead of shortening it. |
| `record_name` | Required for a database. What one record is called, singular ("Task" for an app named "Tasks"). |
| `description` | What the app is for, in a sentence or two. Tape refuses an over-long description. |
| `icon` | The app's icon. See the icon forms below. |
| `record_icon` | The icon of one record, in the same forms as `icon`. |
| `fields` | The app's fields, created in this order. See [Field types and settings](#field-types-and-settings). |
| `hide_name` | Whether the app hides its title (icon and name) while the workspace shows its apps as tabs. Defaults to `true` for a database. Phones show the title regardless. |
| `hide_name_sidebar_navigation` | Whether the app hides its title while the workspace lists its apps in the sidebar. Defaults to `false`. Phones show the title regardless. |

Each `fields` entry has `field_type` and `config`:

```json
{
  "workspace_id": 22695,
  "name": "Projects",
  "record_name": "Project",
  "icon": "🚀",
  "fields": [
    { "field_type": "single_text", "config": { "label": "Title", "primary": true } },
    { "field_type": "status", "config": { "label": "Status", "settings": { "options": [
      { "text": "Open", "means_completed": false },
      { "text": "Done", "means_completed": true }
    ] } } },
    { "field_type": "number", "config": { "label": "Budget", "settings": { "decimals": 2, "unit": "EUR" } } },
    { "field_type": "multi_user", "config": { "label": "Owners" } },
    { "field_type": "single_date", "config": { "label": "Due date", "settings": { "time": "disabled" } } }
  ]
}
```

The result is the app with its fields, shortened here to one field:

```json
{
  "app": {
    "app_id": 90240,
    "name": "Projects",
    "slug": "projects",
    "record_name": "Project",
    "type": "database",
    "workspace_id": 22695,
    "workspace_name": "Operations",
    "icon": { "type": "emoji", "emoji": "🚀" },
    "hide_name": true,
    "hide_name_sidebar_navigation": false,
    "fields": [
      {
        "field_id": 965006,
        "slug": "status",
        "label": "Status",
        "field_type": "status",
        "type": "category",
        "required": true,
        "writable": true,
        "primary": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "show_description": false,
        "options": [
          { "id": 87430, "label": "Open", "means_completed": false },
          { "id": 87431, "label": "Done", "means_completed": true }
        ],
        "multiple": false,
        "settings": {
          "multiple": false,
          "layout": "inline",
          "options": [
            { "id": 87430, "text": "Open", "color": "6E7174", "means_completed": false },
            { "id": 87431, "text": "Done", "color": "6E7174", "means_completed": true }
          ],
          "sorting": "custom",
          "show_option_icons": false,
          "default_value": []
        }
      }
    ]
  }
}
```

**Example prompts:**

-   "Create an app for tracking supplier contracts with fields for supplier, value, start and end date"
-   "Set up a simple app for our onboarding checklist"

**Good to know:**

-   **You need the right role in the workspace.** Tape creates the app only if you're a member of the workspace, directly or through a group. You also need the role the workspace requires for changing apps. Some workspaces let only admins do this. Without that role Tape refuses the call, even in an `open` workspace you can otherwise reach.
-   **A database needs `record_name`.** Tape shows it everywhere it refers to a single record. The Tape API calls it `item_name`, and this tool refuses `item_name` by name.
-   **Arguments must fit the `type`.** `form` and `children` belong to dashboards and forms, and Tape refuses them for a database. An argument the tool doesn't declare, such as `item_name` or `position`, is refused by name, and nothing is created.
-   **The order of `fields` is the app's field order.** No write on this page reorders fields afterwards. Where the new record experience is on for everyone, moving field blocks in the `desktop` tree of the main record layout with `tape-update-blocks` (beta) does, see [Field blocks](https://developers.tapeapp.com/docs/mcp/tools-blocks-reference#field-blocks).
-   **The primary field names every record.** At most one entry may carry `config.primary: true`. Without one, Tape picks the first field that isn't a computed type.
-   **A relation field needs at least one app in `config.settings.referenced_apps`.** Only database apps qualify. Tape refuses a relation field without one, because no record could ever be written to it.
-   **An app has at most one `status` field.** Tape refuses a call that would add a second one, here and in `tape-update-app`.
-   **You can't create a `calculation` field here.** Tape refuses the whole call. Add the field afterwards with `tape-update-app`.
-   **A "not found" error can come from two places.** It can mean the `workspace_id`, or an `app_id` in a relation field's `referenced_apps`. Check both before you pick another workspace.
-   **A read entry can't be pasted here.** A read reports fields flat, while this tool takes `field_type` and `config`.
-   **The call is all or nothing.** If any part is refused, nothing is created.
-   **Not idempotent, and there is no undo.** A repeated call creates a second app, and no tool deletes an app. An app created in the wrong workspace stays there. After a failed or timed-out call, check `tape-get-apps` before you retry.
-   **An icon is an emoji, the ID of a Tape icon such as `contacts`, or `{"type": "graphic", "id": "contacts", "color": "blue"}`** to give a Tape icon a color. A Tape icon sent as a plain ID has no color. The colors are `blue`, `brown`, `gray`, `green`, `lightgray`, `orange`, `pink`, `purple`, `red` and `yellow`. The same forms work for an app's `icon` and `record_icon`, a field's `config.icon` and a workspace's icon. `tape-fetch`, `tape-get-apps` and `tape-search` read icons back in the object form, which you can send back unchanged. An icon uploaded as an image reads back as no icon, so sending an icon replaces it.
-   **The result is the app with its fields.** It includes `icon` and `record_icon` when set. Each field comes with its `icon` when set, every setting under `settings`, and its `slug`. Record writes address a field by the `slug` Tape returns, never by one derived from the label.

## Change a database

`tape-update-app`

Changes an app's name, description, icon and title settings, and a database's record name, record icon and fields. Partial at the argument level, so what you name changes and what you leave out stays as it is. The same tool changes a dashboard or form (beta), see [Build dashboards, forms and record layouts](https://developers.tapeapp.com/docs/mcp/tools-blocks). What a record holds changes with `tape-update-record`. The tool needs `apps:read` and `apps:edit`, and you need **Full access** to the app.

| Argument | Description |
| --- | --- |
| `app_id` | Required. The app to change, from `tape-get-apps`, `tape-search` or `tape-fetch`. |
| `name` | The app's new name. It doesn't rename the records. `null` is refused. |
| `record_name` | What one record is called, singular. `null` is refused. |
| `description` | What the app is for. `null` clears it, and it then reads back as `""`. Tape refuses an over-long description and applies nothing. |
| `icon`, `record_icon` | New icons, in the forms under [Create a database](#create-a-database). Leave them out to keep them. `null` is refused, so an icon can't be cleared. |
| `hide_name`, `hide_name_sidebar_navigation` | Whether the app hides its title, as under [Create a database](#create-a-database). |
| `fields` | Fields to create or update. Fields you don't name stay as they are. |

`record_name`, `record_icon` and `fields` are refused on a dashboard or form. A call that names nothing to change is refused.

A `fields` entry with `field_id` updates that field. An entry with `field_type` creates a new field after the existing ones.

```json
{
  "app_id": 90240,
  "description": "Client projects and their budgets.",
  "fields": [
    { "field_id": 965007, "config": { "label": "Budget (EUR)", "required": true } },
    { "field_type": "single_category", "config": { "label": "Priority", "settings": { "options": [
      { "text": "High", "color": "red" },
      { "text": "Low" }
    ] } } }
  ]
}
```

The result is the app after the write. The new field reads back like this, with the palette color as hex:

```json
{
  "field_id": 965016,
  "slug": "priority",
  "label": "Priority",
  "field_type": "single_category",
  "type": "category",
  "required": false,
  "writable": true,
  "primary": false,
  "always_hidden": false,
  "hidden_if_empty": false,
  "show_description": false,
  "options": [
    { "id": 833511, "label": "High" },
    { "id": 833512, "label": "Low" }
  ],
  "multiple": false,
  "settings": {
    "multiple": false,
    "layout": "dropdown",
    "options": [
      { "id": 833511, "text": "High", "color": "FE001A" },
      { "id": 833512, "text": "Low", "color": "6E7174" }
    ],
    "sorting": "custom",
    "show_option_icons": false,
    "default_value": []
  }
}
```

**Example prompts:**

-   "Add a priority field to the tasks app"
-   "Rename the 'Owner' column to 'Account manager'"
-   "Make the due date field required"

**Good to know:**

-   **This tool doesn't delete.** It removes no field, no option and no custom label, and no other tool does either. An option you leave out of `options` is kept. A call that sends `options_to_delete`, or a `custom_labels` list that leaves a label out, is refused. A person removes them in the Tape app.
-   **Some changes aren't possible here.** You can't change a field's `field_type`, turn a single category into a multi category or back, or change the `format` of a `multi_text` field. No write on this page reorders fields. Tape ignores `config.position` as a string and rejects it as a number.
-   **Tape appends a new field at the end.** Where the new record experience is on for everyone, it goes before the fields in the details panel of the main record layout. A repeated create entry adds a second field with the same label.
-   **Each entry needs `field_id` or `field_type`.** `config.label` is required on every entry. A `field_id` that isn't a field of this app is refused.
-   **An update entry replaces the field's top-level `config`.** Leaving out `required`, `always_hidden` or `hidden_if_empty` resets it to `false`. `description`, `primary`, `show_description` and `icon` keep their value when you leave them out. Read the field with `tape-fetch` and `type: "app"` first, and send it back whole with your change.
-   **`config.settings` merges.** What you leave out is kept, so a label-only change keeps a number field's `unit` and `decimals` and a category field's options. A few date and phone settings reset, see [Field types and settings](#field-types-and-settings).
-   **Send only the settings you change.** `options` or `referenced_apps` sent from an older read undo renames made since. `read_only_settings` are ignored.
-   **An `options` or `custom_labels` entry with an existing `id` renames that value.** Every record that holds it reads differently afterwards.
-   **`config.primary: true` moves the app's primary field.** This renames every record. At most one entry per call may carry it. Sending `primary: false` on the current primary field is refused unless another field takes its place.
-   **`name` and `record_name` change independently.** Renaming the app doesn't rename its records.
-   **You can add a `calculation` field here.** A calculation script reaches values only through tokens. An unrecognized token is accepted and leaves the field empty.
-   **A new relation field needs at least one app in `referenced_apps`.**
-   **The call is all or nothing.** If any part is refused, nothing is applied.
-   **An argument the tool doesn't declare is refused.** A call that sends `fields_to_delete`, for example, is refused by name, and nothing is applied.
-   **An icon you replace can't be restored.** An icon uploaded as an image reads as absent, so read the app first.
-   **Not idempotent, and flagged destructive.** Not deleting is not the same as not losing data, because a field entry overwrites what it touches. There is no undo.
-   **The result is the app after the write**, a database with its fields.

## Field types and settings

`tape-create-app` and `tape-update-app` share one field grammar. Read it in the MCP resource `tape://docs/app-field-spec`, or one type at `tape://docs/app-field-spec/{field_type}`. Read it as a resource, not with a URL-fetching tool. The template takes the field's own `field_type`, such as `single_category`, not the coarse type a read reports beside it.

Every entry's `config` takes these members:

-   `label` (required)
-   `description` and `show_description`
-   `icon`, in the icon forms above (`null` removes it)
-   `required`, `hidden_if_empty` and `always_hidden`
-   `primary`
-   `settings`, the type's own settings below

| Field type | Settings in `config.settings` |
| --- | --- |
| `single_text` | `default_value`. `format` and `formatted` are read-only. |
| `multi_text` | `format` (`html` or `plain`, fixed once the field exists), `default_value` |
| `single_category`, `multi_category` | `options` (required on create, each with `text`, `color`, `icon` as an emoji, `description`, and `id` on update), `layout` (`list`, `dropdown`, `inline`), `sorting` (`custom`, `alphabetical`, `alphabetical_reverse`), `show_option_icons`, `default_value` |
| `status` | Like a category field. Every option needs `means_completed`, and `layout` also allows `process`. A status field reads as `required: true`. |
| `single_date` | `time` (`disabled`, `enabled`, `required`), `calendar`, `is_due_date_of_status_field`, `date_format` (`full`, `long`, `short`, `numeric`, `relative`, `null` resets it), `default_value` (`exact`, `relative_to_today` with a `start_offset` in days, weeks or months, or `relative_to_now`) |
| `range_date` | As `single_date`, plus `end` (`enabled`, `required`, `disabled`). `default_value` also takes `end` and `end_offset`. |
| `number` | `decimals` (`null` means automatic), `prefix`, `suffix`, `unit`, `unit_location` (`prefix`, `suffix`, `prefix_and_suffix`), `number_format` (`number`, `percent`, `currency`, `compact`), `disallow_negative_values`, `hide_thousand_separator`, `default_value`, `colors` |
| `calculation` | `script` (required), `return_type` (`text`, `number`, `date`), the display settings of a number or date field, `trigger_webhooks`, `trigger_automations` |
| `single_relation`, `multi_relation` | `referenced_apps` (required on create, each with `app_id`, `view_id` and `display`), `sorting`, `default_value` (record IDs), `only_allow_single_entry` (multi only) |
| `single_user`, `multi_user` | `default_value` (`user`, `user_group`, `workspace_members`, `workspace_admins`, `created_by`), `notify_assignees`, `assignees_auto_follow`, `show_all_organization_users`, `show_in_focus`, `only_allow_single_entry` (multi only) |
| `single_attachment` | No settings. |
| `multi_attachment` | `only_allow_single_entry` |
| `multi_image` | `only_allow_single_entry`, `layout` (`small`, `medium`, `large`) |
| `multi_email` | `only_allow_single_entry`, `label_setting` (`default`, `custom_only`, `none`), `custom_labels` (each with `id` and `label`), `default_value` |
| `multi_phone` | As `multi_email`, plus `call_link_scheme` (`tel`, `callto`). `label_setting` also allows `extended`. |
| `multi_link` | As `multi_email`, plus `show_full_url`. `label_setting` takes `default`, `url`, `social_profile`, `custom_only` or `none`. |
| `checklist` | `show_in_focus`, `show_completed`, `default_value` (`title`, `description`, `completed`, `priority` as `low`, `medium`, `high` or `urgent`, `due_date`, `assignee`) |
| `single_location` | `has_map`, `default_value` (an exact location or `current_location`) |
| `unique_id` | `prefix`, `suffix`, `min_digits`, `unit`, `unit_location` |
| `created_on`, `last_modified_on` | `show_time`, `date_format` |
| `created_by`, `last_modified_by` | No settings. |

**Good to know:**

-   **An option `color` is a palette name.** The names are `default`, `gray`, `brown`, `orange`, `yellow`, `green`, `blue`, `purple`, `pink` and `red`. The hex a read reports for a palette color, without `#`, works too. Tape stores any other value as `default`, without an error. A new option without `color` is gray, and an update entry that leaves it out keeps the color.
-   **Number colors use `colors`.** It takes `enabled`, `static_color` and `rules`, each rule with `color`, `comparison` and `value`. The colors are `default`, `gray`, `brown`, `orange`, `yellow`, `green`, `blue`, `purple`, `pink` and `red`. The comparisons are `greater_than`, `greater_than_or_equal`, `less_than`, `less_than_or_equal`, `equals` and `not_equal`. A `percent` number stores the fraction.
-   **A relation `display` controls how linked records look.** It takes `title_first`, `show_labels`, `field_ids`, `field_order` and `full_line_field_ids`. On update, `[]` or `null` for `referenced_apps` removes every app. Tape then refuses every record write to the field.
-   **Some settings reset on update when you leave them out.** A date field's `time` returns to `enabled`. A `single_date` field's `calendar` returns to `false`. A `range_date` field's `end` turns `required` into `enabled`. A `multi_phone` field's `call_link_scheme` returns to `tel`.
-   **Custom labels can't be removed.** A `custom_labels` list that leaves a label out is refused.
-   **Some settings act only in the Tape app.** `default_value` applies only to records created in the Tape app. `disallow_negative_values` and `only_allow_single_entry` aren't enforced on record writes through the API.
-   **A calculation script reaches values through tokens.** A token looks like `@[Amount](field_<id>)`. The resource's `script_grammar` lists every token form, the aggregations, the result types and the functions the script can use. A result that isn't text, a number or a date leaves the field empty without an error.

## Create a view

`tape-create-view`

Creates a saved view on a database app, a stored query with its own filters, sort, grouping and layout. The tool needs `apps:edit`, and you need **Can share** or **Full access** to the app. `tape-query-records` with mode `view` runs it later. To read records without storing anything, use `tape-query-records` with `filters`. Only a view sorts and groups.

| Argument | Description |
| --- | --- |
| `app_id` | Required. The database app to create the view on. IDs are unique only within a kind, so a record or view ID here can name an unrelated app. |
| `name` | Required, not blank. Names aren't unique, so refer to the view by its `view_id` afterwards. |
| `layout` | Required. `table` (a grid), `list` or `board` (kanban columns). It changes how Tape draws the view, not which records it returns. |
| `filters` | The view's filters, combined with AND. Leave it out to show every record. |
| `sort_by` | The `field_id` to sort by. Leave it out for manual order. |
| `sort_desc` | `true` for descending. Ignored without `sort_by` in the same call. |
| `fields` | Per-field display settings, a map keyed by `field_id`. |
| `split_by` | Groups the records into sections by one field. |
| `show_progress` | Progress bars, `none` (the default), `view` (one for the whole view), `split_by` (one per section, shown only with `split_by`) or `all`. |
| `table` | Table settings, accepted only when the layout is `table`. |
| `board` | Board settings, accepted only when the layout is `board`. |

A filter needs five members. Get `field_id` and `field_type` from `tape-fetch` with `type: "app"`.

```json
{
  "app_id": 90240,
  "name": "Open projects board",
  "layout": "board",
  "filters": [
    { "field_id": 965006, "field_type": "status", "type": "status", "match_type": "incomplete", "values": [] }
  ],
  "sort_by": 965007,
  "sort_desc": true,
  "board": {
    "group_by_field_id": 965006,
    "card_preview_field_id": null,
    "card_size": "medium",
    "large_text": false,
    "hide_empty_columns": false,
    "color_columns": true,
    "fit_preview_image": false
  }
}
```

The result is the view as stored. Tape filled in `fields`, which hides the other fields on the new board:

```json
{
  "view": {
    "view_id": 189655,
    "app_id": 90240,
    "name": "Open projects board",
    "is_default": false,
    "private": false,
    "layout": "board",
    "sort_by": 965007,
    "sort_desc": true,
    "filters": [
      { "field_id": 965006, "field_type": "status", "type": "status", "match_type": "incomplete" }
    ],
    "fields": {
      "965006": { "hidden": true },
      "965007": { "hidden": true },
      "965008": { "hidden": true },
      "965009": { "hidden": false },
      "965010": { "hidden": true },
      "965016": { "hidden": true }
    },
    "split_by": null,
    "show_progress": "none",
    "table": null,
    "board": {
      "group_by_field_id": 965006,
      "card_preview_field_id": null,
      "card_size": "medium",
      "large_text": false,
      "hide_empty_columns": false,
      "color_columns": true,
      "fit_preview_image": false
    }
  }
}
```

**Example prompts:**

-   "Create a board view grouped by status in the deals app"
-   "Add a view showing only tasks due this week, sorted by priority"
-   "Make a view of contacts without an email address"

**Good to know:**

-   **Filters are combined with AND.** There is no OR. The grammar of each field type is the MCP resource `tape://docs/filter-spec`, or `tape-fetch` with `type: "filter_spec"`. The view settings are in `tape://docs/view-spec`.
-   **The filter `type` can differ from the type an app read reports.** A status field filters as `status`, although the read reports it as `category`. `created_on` and `last_modified_on` filter as `date`, and `created_by` and `last_modified_by` as `contact`.
-   **A filter with values on a date, created-on, last-modified-on, calculation or checklist field needs `relative_date_type`, or `relative_date_range_type` for `within`.** The tool refuses it before saving. This covers every calculation and every checklist filter with values, also when the value isn't a date, such as a number, a text or a person. For such a value send `"relative_date_type": "exact_date"`, which Tape ignores.
-   **Several values in one filter need the right `match_type`.** On fields that hold options, people or records, use `any` to match one of several values and `none` to exclude them. On `multi_category`, `multi_user` and `multi_relation` fields, `equal` (exactly these) and `contains` (all of these) read every value too. The tool refuses any other filter with more than one value before saving, so send one value per filter there.
-   **Filters without a `field_id` are refused on views.** These are `app_record_id`, `created_at` and `last_modified_at`. They work with `tape-query-records`. On a view, filter the app's own created-on, last-modified-on or unique ID field instead.
-   **A filter Tape can't read is reported after the view is stored.** The error names the `field_id` and says the view was created. Fix it with `tape-update-view` instead of repeating the call. Any other refusal creates nothing.
-   **Some arguments succeed without doing what you asked.** A `sort_by` that names a field that exists nowhere is dropped, and Tape saves the view unsorted. A `sort_by` of another app's field is refused. Check `sort_by` in the result.
-   **`fields` changes only the Tape UI.** Each entry is `{"hidden": boolean, "width": number}`, and `hidden` is required. `width` is in pixels and matters only in a table. A field you leave out takes the default of the layout. In a `table` it's visible. In a `list` or `board` it's hidden, unless it's the primary field. `{}` gives every field that default. `tape-query-records` still returns every field.
-   **`split_by` takes `field_id`, `period`, `sorting` and `limit`.** `period` is `day`, `weekday`, `week`, `month` or `year`. `sorting` is `label_asc`, `label_desc`, `value_asc` or `value_desc`. Tape fills in a `period` and `sorting` you leave out. Tape refuses a `limit` that is too high.
-   **`table` takes `row_height` and `wrap_cells`, both required.** `row_height` is `short`, `medium`, `tall` or `extra_tall`.
-   **`board` takes seven members, all required.** They are `group_by_field_id`, `card_preview_field_id`, `card_size`, `large_text`, `hide_empty_columns`, `color_columns` and `fit_preview_image`. `group_by_field_id` must be a status or single category field, or `null`. `card_preview_field_id` must be an attachment or image field, or `null`. `card_size` is `small`, `medium` or `large`.
-   **A view keeps the settings of the layout it isn't in.** They return when you switch back.
-   **Remove top-level `null` keys to copy a view.** A view read with `tape-fetch` can hold `null` in `name`, `sort_by`, `split_by`, `table` or `board`, and this tool refuses it there. `name` is required, so send one of your own if it reads as `null`. Keep a `null` inside `board`, because all seven members are required. A `null` inside `split_by` can stay too.
-   **A view created here is public.** Everyone who can see the app sees it.
-   **No tool makes a view the default or makes it private.** `is_default` and `private` are refused as unknown arguments, like any other argument the tool doesn't declare. To copy a view from a read, remove `view_id`, `is_default`, `private` and every top-level `null` key.
-   **Not idempotent, and no tool deletes a view.** The tool carries `destructiveHint: false`. After a failed or timed-out call, check the app's views with `tape-fetch` and `type: "app"` before you retry. A "not found" error also answers an app you can't reach, so it never means the app is gone.
-   **The result is the view as stored**, including what Tape filled in.

## Change a view

`tape-update-view`

Changes a saved view's name, layout, filters, sort, grouping or display settings. The tool needs `apps:edit`. You also need **Can share** or **Full access** to the app, except for your own private view. `view_id` is required. It comes from `tape-fetch` with `type: "app"` or from `tape-create-view`. IDs are unique only within a kind, so an app or record ID here can overwrite an unrelated view. Every other argument works as in [Create a view](#create-a-view) and is optional.

```json
{
  "view_id": 189655,
  "name": "Open projects",
  "layout": "table",
  "table": { "row_height": "medium", "wrap_cells": true }
}
```

The result is the whole view after the write. Switching to `table` here showed every field again, and the stored sort stayed.

**Example prompts:**

-   "Rename this view to 'Sprint board'"
-   "Filter this view to open items only"
-   "Group the view by owner instead of by status"

**Good to know:**

-   **An argument you leave out stays as it is, but an argument you send replaces what's stored.** `filters`, `fields`, `split_by`, `table` and `board` are replaced as whole values and never merged. Send one filter and the view has one filter. Read the view first with `tape-fetch` and `type: "view"`, and send back the complete value with your change.
-   **`null` clears `filters`, `fields`, `sort_by` and `split_by`.** `[]` also removes every filter, so the view returns every record. `null` on `sort_by` sets manual order.
-   **`null` is refused on `name`, `table` and `board`.** Leave `name` out to keep the current name. A view read can report `"name": null` for an unnamed view, and `table` or `board` as `null` for the layout the view isn't in. Drop those keys before you send the body back.
-   **A new `sort_by` needs `sort_desc` in the same call.** Otherwise a descending view would silently turn ascending, so the call is refused. `sort_desc` alone is ignored while the view has no sort.
-   **A `fields` entry you leave out returns to the default of the layout.** In a `table` the field is visible. In a `list` or `board` it's hidden, unless it's the primary field. `{}` and `null` reset every field.
-   **A `split_by` member you leave out returns to Tape's default**, not to the stored value.
-   **`show_progress` stays as it is when you leave it out.** Switching `layout` keeps the settings of the layout you leave.
-   **A call with only `view_id` is refused.** Send at least one other argument.
-   **A refused call changes nothing**, except a filter Tape can't read. That is reported after the write, and the previous filters are gone. Read the view again and send the corrected set.
-   **There is no undo and no locking.** A person's edit between your read and your write is overwritten, and everyone using the view sees the change.
-   **`is_default`, `private` and `app_id` are refused as unknown arguments.** No tool makes a view the default or private, or moves it to another app.
-   **A "not found" error also answers a view you can't see.** Don't create a replacement.
-   **Not idempotent, and flagged destructive.** The result is the view after the write. Check it, since some outcomes are silent.

## Create a workspace

`tape-create-workspace`

Creates a workspace, the top-level container for apps. A new database usually belongs in an existing workspace, created there with `tape-create-app`. The tool needs `workspaces:edit`. It carries `destructiveHint: false` and isn't idempotent.

| Argument | Description |
| --- | --- |
| `name` | Required. The workspace's name, for example "Marketing". Names aren't unique, so check `tape-get-workspaces` first. |
| `type` | Required. `private`, `open` or `closed`. No tool changes it later. |
| `description` | What the workspace is for, in one or two sentences, shown to people in Tape. |
| `icon` | The workspace's icon, in the forms under [Create a database](#create-a-database). |

```json
{
  "name": "Recruiting 2027",
  "type": "private",
  "description": "Hiring pipeline and interview notes.",
  "icon": { "type": "graphic", "id": "contacts", "color": "blue" }
}
```

```json
{
  "workspace": {
    "workspace_id": 22731,
    "name": "Recruiting 2027",
    "slug": "recruiting-2027",
    "type": "private",
    "description": "Hiring pipeline and interview notes.",
    "icon": { "type": "graphic", "id": "contacts", "color": "blue" }
  }
}
```

**Example prompts:**

-   "Create a private workspace called Recruiting 2026"

**Good to know:**

-   **`type` decides who reaches everything inside.** `open` gives every member of the organization full access without an invitation, including editing and sharing records. `closed` is visible, but nobody gets access until invited. `private` is for invited people only. With no signal from the person, the assistant uses `private`. "So the team can see it" usually means `closed` plus an invitation, not `open`.
-   **The tool doesn't offer `default`.** A default workspace makes every user of the organization a member, which is a decision for a person in Tape.
-   **Requires a token whose content access is All.** Tape refuses a token limited to selected workspaces and apps outright. The refusal reads "not found" although the call takes no ID, so a broader set of capabilities won't fix it. See [Content access](https://developers.tapeapp.com/docs/api/personal-access-tokens#content-selection).
-   **Your organization may let only admins create workspaces.** In that case, and with a limited token, retrying doesn't help. Ask the person to create the workspace in Tape.
-   **Not idempotent, and no tool deletes a workspace.** A repeated call leaves two workspaces with the same name. After a failed call, check `tape-get-workspaces` before you retry.
-   **The result is the workspace** with its `workspace_id`, `name`, `slug`, `type`, `description` and `icon` when set.

## Change a workspace

`tape-update-workspace`

Changes a workspace's name, description or icon. The tool needs `workspaces:edit`. `workspace_id` is required. It comes from `tape-get-workspaces` or an app's `workspace_id`. IDs are unique only within a kind, so an app ID here can be another workspace's ID. Send at least one of `name`, `description` or `icon`. What you leave out stays as it is.

**Example prompts:**

-   "Rename the Sales workspace to Revenue"
-   "Give the Recruiting workspace a proper description"

**Good to know:**

-   **You need the Admin role in the workspace.** A wrong `workspace_id` answers with the same permission error, whether it's missing, belongs to another organization or is an app ID. Confirm the ID with `tape-get-workspaces` before you conclude you lack rights.
-   **You can't change the workspace `type`, its members or its slug with these tools.** `type` is refused as an unknown argument, and nothing is changed. These are decisions for a person in Tape.
-   **Nothing can be cleared here.** `null` and an empty string are refused, so you can't clear a description or icon. This differs from `tape-update-record`, where `null` clears a field.
-   **Idempotent, and flagged destructive.** An update overwrites the stored value. The result is the workspace as stored.

## Next steps

[

Manage databases and views

what the assistant can build.

](https://developers.tapeapp.com/docs/mcp/tools-databases)[

Build dashboards, forms and record layouts

create a dashboard or form with `tape-create-app` (beta).

](https://developers.tapeapp.com/docs/mcp/tools-blocks)[

Create and update records

fill a new database with records.

](https://developers.tapeapp.com/docs/mcp/tools-records)[

Security best practices

what the tools can't delete, and what the credential can.

](https://developers.tapeapp.com/docs/mcp/security)
