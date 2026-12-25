---
id: block
title: Block (beta)
sidebar_label: Overview
description: Read and edit dashboards, forms and record layouts, block by block.
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';
import Link from '@docusaurus/Link';

import { useEffect } from 'react';

export const AnchorRedirect = ({ map }) => {
  useEffect(() => { const h = window.location.hash.slice(1); if (map[h]) window.location.replace(map[h]); }, []);
  return null;
};

<AnchorRedirect map={{"append-block-children": "/docs/api/resource/block/append-block-children", "retrieve-a-block": "/docs/api/resource/block/retrieve-a-block", "retrieve-block-children": "/docs/api/resource/block/retrieve-block-children", "update-a-block": "/docs/api/resource/block/update-a-block", "delete-a-block": "/docs/api/resource/block/delete-a-block", "retrieve-the-page-of-an-app": "/docs/api/resource/block/retrieve-the-page-of-an-app", "retrieve-a-record-layout": "/docs/api/resource/block/retrieve-a-record-layout", "move-a-block": "/docs/api/resource/block/move-a-block", "restore-a-block": "/docs/api/resource/block/restore-a-block", "batch": "/docs/api/resource/block/batch-update-blocks"}} />

Use these endpoints to read and build dashboards, forms and record layouts through the API.

Dashboards, forms and record layouts are made of *blocks*. Headings, text, toggles, lists, sections, columns, tabs, images, field blocks and reports are all blocks. The block endpoints read them as a nested tree and create, update, move, delete and restore the blocks in it.

:::caution Beta
The block endpoints are in beta. Dashboards, forms and record layouts in the Tape app are not. Changes stay additive under `/v1`, so new keys and values may still be added.
:::

:::info Which capability do I need?
Endpoints that read blocks need `apps:read`. Endpoints that change blocks need `apps:edit`. See [Capabilities](/docs/api/capabilities).
:::

## Endpoints

| Method | Path | What it does |
| --- | --- | --- |
| `GET` | `/v1/block/app/{app_id}` | [Retrieve the blocks of an app](/docs/api/resource/block/retrieve-the-page-of-an-app), the whole tree of a dashboard or form |
| `GET` | `/v1/block/record-layout/{record_layout_id}` | [Retrieve a record layout](/docs/api/resource/block/retrieve-a-record-layout), one tree of a record layout |
| `GET` | `/v1/block/{block_id}` | [Retrieve a block](/docs/api/resource/block/retrieve-a-block), one block without its children |
| `GET` | `/v1/block/{block_id}/children` | [Retrieve block children](/docs/api/resource/block/retrieve-block-children), the direct children, one page at a time |
| `POST` | `/v1/block/{block_id}/children` | [Append block children](/docs/api/resource/block/append-block-children), nested to any depth up to the [nesting limit](#limits) |
| `PUT` | `/v1/block/{block_id}` | [Update a block](/docs/api/resource/block/update-a-block) |
| `POST` | `/v1/block/{block_id}/move` | [Move a block](/docs/api/resource/block/move-a-block) within the same tree |
| `DELETE` | `/v1/block/{block_id}` | [Delete a block](/docs/api/resource/block/delete-a-block) with its children |
| `POST` | `/v1/block/{block_id}/restore` | [Restore a block](/docs/api/resource/block/restore-a-block) with its children |
| `POST` | `/v1/block/batch/app/{app_id}` | [Batch update blocks](/docs/api/resource/block/batch-update-blocks) in a dashboard or form, all or nothing |
| `POST` | `/v1/block/batch/record-layout/{record_layout_id}` | [Batch update blocks](/docs/api/resource/block/batch-update-blocks) in one tree of a record layout, all or nothing |

## Trees and root blocks

- A **dashboard app** and a **form app** each hold one tree of blocks.
- A **database app** holds its blocks in [record layouts](/docs/api/resource/record-layout). Each record layout has two trees, one for `desktop` and one for `mobile`. With a custom mobile layout, phones show the mobile tree as soon as it holds blocks.

Every tree starts at a **root block** of type `dashboard`, `form` or `record_layout`. Blocks nest. A block that can hold children, such as the root, a column, a box, a toggle or a tab, lists them in order.

Two **system blocks** sit outside the children of their root, a form's submit button and the references block of a record layout tree. The root names them in `form.submit_button_block_id` and `record_layout.references_block_id`. You can read and update roots and system blocks, but you can't create, move or delete them.

To create a dashboard or form app, use [Create an app](/docs/api/resource/app#create-an-app) with `type`. The app's `root_block_id` names its root block.

## Access

- **Reading** blocks needs at least view access to their app. If a block names an app, view, field, record, user or user group you can't see, the response carries its ID only, never its name.
- **Writing** needs **Full access** to the app. Without it, a write returns `403`. You must also be able to see everything the write references. A reference you can't see is refused exactly like one that doesn't exist.
- To create a field in a form, you also need **Full access** to the form's data source, because the field is created there. Without it, the write returns `400`. A personal access token limited to selected apps or workspaces must then also select that data source. It must also select the source and comparison app of a report it sets or restores. Otherwise Tape refuses the whole request with `404`. A report that keeps its apps can still be edited.
- Only credentials that act as a user can read or write blocks. That is a personal access token, an OAuth access token or an existing user API key. Automation API keys are refused with `400`, for reads too.
- People can edit the same dashboard, form or record layout in Tape at the same time. The last write wins, unless you send `if_version`. See [Change blocks safely](#change-blocks-safely).

## The block object

[Retrieve a block](/docs/api/resource/block/retrieve-a-block) returns this object for a text block on a dashboard:

```json title="Block"
{
  "object": "block",
  "block_id": "a14324f0-d0db-4428-975b-9a6fb07f9fc3",
  "type": "text",
  "app_id": 90219,
  "parent": {
    "type": "block",
    "block_id": "d6f9ce8f-3f94-4792-96e0-338b1c8037ca"
  },
  "has_children": false,
  "version": 2,
  "created_on": "2026-12-19 17:07:06",
  "created_on_utc": "2026-12-19 16:07:06",
  "last_modified_on": "2026-12-19 17:07:06",
  "last_modified_on_utc": "2026-12-19 16:07:06",
  "created_by": {
    "type": "user",
    "user_id": 503867,
    "name": "Juliet Adams"
  },
  "last_modified_by": {
    "type": "user",
    "user_id": 503867,
    "name": "Juliet Adams"
  },
  "deleted_on": null,
  "deleted_on_utc": null,
  "text": {
    "rich_text": [
      {
        "type": "text",
        "text": {
          "content": "Updated every morning.",
          "link": null
        },
        "annotations": {
          "bold": false,
          "italic": false,
          "strikethrough": false,
          "underline": false,
          "code": false,
          "color": "default"
        },
        "plain_text": "Updated every morning."
      }
    ]
  },
  "rules": []
}
```

| Property | Type | Description |
| --- | --- | --- |
| `object` | string | `"block"` for every block. |
| `block_id` | string | The block ID, a lowercase UUID that Tape generates. |
| `type` | string | The block type. See [Block types](#block-types). |
| `<type>` | object | The type payload, under a key named like the type, for example `"text": { … }`. |
| `app_id` | number | The app the block belongs to. That is the dashboard or form app, or the database app of the record layout. |
| `record_layout_id`, `platform` | string | Present only when the block sits in a record layout. They name the layout and its tree (`desktop` or `mobile`). |
| `parent` | object | `{ "type": "app", "app_id" }` for a dashboard or form root, `{ "type": "record_layout", "record_layout_id" }` for a layout root, `{ "type": "block", "block_id" }` otherwise. |
| `has_children` | boolean | Whether the block has children. |
| `children` | array | The children, in order. Present in tree reads and in create responses, on blocks that can hold children. |
| `version` | number | Goes up with every change of the block. Send it back as `if_version` to refuse a stale write. |
| `created_on`, `created_on_utc` | string | When the block was created. |
| `last_modified_on`, `last_modified_on_utc` | string | When the block last changed. |
| `created_by`, `last_modified_by` | object \| null | `{ "type": "user", "user_id", "name" }`. `name` is missing for a user you can't see. `null` when unknown. |
| `deleted_on`, `deleted_on_utc` | string \| null | `null` while the block is live, otherwise when it was deleted. |
| `rules` | array | Show and hide rules, `[]` when there are none. See [Rules](#rules). |
| `validation_issues` | array | Present only when the stored block breaks a rule of the API. See [Stored blocks that break a rule](#stored-blocks-that-break-a-rule). |

**General behavior**

- Everything except the type payload and `rules` is read-only. A write that sends a read-only key is refused with `read_only_key`. Nothing is dropped silently.
- A payload holds the block's content at its top level and its presentation in a `style` object, for example `{ "type": "text", "text": { "rich_text": […], "style": { "color": "blue", "alignment": "center" } } }`. The report block is the exception. Its data binding is at the top level, followed by `comparison` and `style`.
- A style key that was never set is left out of reads and follows the app's default. A value that was set is returned, even when it equals the default.
- If you read a payload and write it back unchanged, nothing changes.
- Tape doesn't clean up after a write. A write that would leave a column list with a single column, or a column without a block, is refused. Tape only rebalances column widths and keeps a details panel as the last child of its root.

## Rich text

Text is a list of items. An item is plain text with annotations and an optional link, or a mention of a user, a user group, an app, a record or a date. This text block names a user, a record and a date:

```json title="Rich text, as a read returns it"
[
  {
    "type": "text",
    "text": {
      "content": "Owner ",
      "link": null
    },
    "annotations": {
      "bold": true,
      "italic": false,
      "strikethrough": false,
      "underline": false,
      "code": false,
      "color": "default"
    },
    "plain_text": "Owner "
  },
  {
    "type": "mention",
    "mention": {
      "type": "user",
      "user": {
        "user_id": 503867,
        "name": "Juliet Adams"
      }
    },
    "annotations": {
      "bold": false,
      "italic": false,
      "strikethrough": false,
      "underline": false,
      "code": false,
      "color": "default"
    },
    "plain_text": "Juliet Adams"
  },
  {
    "type": "text",
    "text": {
      "content": ", biggest deal ",
      "link": null
    },
    "annotations": {
      "bold": false,
      "italic": false,
      "strikethrough": false,
      "underline": false,
      "code": false,
      "color": "default"
    },
    "plain_text": ", biggest deal "
  },
  {
    "type": "mention",
    "mention": {
      "type": "record",
      "record": {
        "record_id": 180528169,
        "title": "Birch solar"
      }
    },
    "annotations": {
      "bold": false,
      "italic": false,
      "strikethrough": false,
      "underline": false,
      "code": false,
      "color": "default"
    },
    "plain_text": "Birch solar"
  },
  {
    "type": "text",
    "text": {
      "content": ", next review ",
      "link": null
    },
    "annotations": {
      "bold": false,
      "italic": false,
      "strikethrough": false,
      "underline": false,
      "code": false,
      "color": "default"
    },
    "plain_text": ", next review "
  },
  {
    "type": "mention",
    "mention": {
      "type": "date",
      "date": {
        "start_date": "2027-01-14",
        "start_time": null,
        "time_zone": null,
        "format": "relative"
      }
    },
    "annotations": {
      "bold": false,
      "italic": false,
      "strikethrough": false,
      "underline": false,
      "code": false,
      "color": "default"
    },
    "plain_text": "2027-01-14"
  }
]
```

- `annotations` is optional on writes. Reads return all six keys. `color` is a text or background color.
- `link.url` accepts `http`, `https`, `mailto` and `tel`, or a link to a block of the same tree. Such a link is `#` followed by the block ID without dashes.
- Mentions are `user` (`user_id`), `user_group` (`user_group_id`), `app` (`app_id`), `record` (`record_id`) and `date` (`start_date`, `start_time` or `null`, `time_zone` or `null`, `format: "relative"`). A mention must name something you can see. In reads, a mention of something you can't see carries its ID only, and its `plain_text` is empty.
- `plain_text`, and a mention's `name` and `title`, are read-only output. Tape ignores them in writes.
- One text item can't be too long. Split longer text into several items.

## Rules

Blocks carry `rules`, which show or hide the block depending on a condition. This rule shows a block only while the single select field `964967` holds option `833501`:

```json title="Rule"
{
  "filter": {
    "operator": "and",
    "conditions": [
      {
        "type": "field",
        "field_id": 964967,
        "match_type": "is_any_of",
        "values": [
          {
            "type": "option",
            "option_id": 833501
          }
        ]
      }
    ]
  },
  "actions": [
    {
      "type": "show_block"
    }
  ]
}
```

- A rule reads as `{ rule_id, disabled, always_apply, filter, actions, is_broken }`. Conditions carry a `condition_id` and actions an `action_id`. Tape generates these IDs, so a new rule sends none of them.
- Condition types are `field` (`field_id`, `match_type`, `values`), `group` (`operator`, `conditions`), `current_user`, `record_state` and `device`. An entry of `values` is `{ "type": "option", "option_id": 1 }`, or `{ "type": "field", "field_id": 964967 }` to compare with another select or status field of the same record. Every condition except a group needs a `match_type`.
- A `current_user` condition takes the `match_type` `is_any_of` or `is_none_of` and a list of `targets`. A target is `{ "type": "user", "user_id": 12 }`, `{ "type": "user_group", "user_group_id": 3 }` or `{ "type": "role", "role": "guests" }`. The roles are `workspace_admins`, `workspace_members`, `guests` and `visitors`.
- A `record_state` condition takes the `match_type` `is` or `is_not` and the `value` `during_creation` or `after_creation`. It works in record layouts only.
- A `device` condition takes the `match_type` `is` or `is_not` and the `value` `desktop` or `mobile`.
- A `field` condition can't be used on a dashboard.
- Match types of a field condition depend on the field. Single select takes `is`, `is_not`, `is_any_of` and `is_none_of`. Multi select takes `has_any_of`, `has_all_of`, `is_exactly` and `has_none_of`. Status takes the four single select types plus `is_completed` and `is_incomplete`. Every field type takes `is_empty` and `is_not_empty`.
- Condition groups can be nested. A group that is nested too deeply is refused with `limit_exceeded`.
- In a form, a condition can't test a unique ID, created on, created by, last modified on or last modified by field (`invalid_combination`). A form fills a new record, which doesn't have these values yet.
- Actions are `show_block` and `hide_block`. Rules apply in order, and a later rule decides between showing and hiding. Rules change what people see. They don't restrict access to the data.
- Root blocks, `column_list`, `column` and `details_panel` blocks can't carry rules. Toggles, sections, list items and callouts carry rules as a box does. A rule that hides one of them hides everything inside it.
- Rules that hold custom code are returned, but you can't create or change them through the API. A `rules` list in an update replaces the other rules and keeps the custom code rules, at their place in the list when you leave them out.
- `is_broken` is read-only. It is `true` when a rule names a field that no longer exists.

## Block types

Every block carries its payload under a key named like its type. Every block except a root, a column or a details panel also takes `style.spacing_bottom` (`small`, `medium`, `large`, `extra_large`).

Colors (`style.color`) are `default`, `gray`, `brown`, `orange`, `yellow`, `green`, `blue`, `purple`, `pink`, `red`, or one of their `_background` forms. An icon is an emoji `{ "type": "emoji", "emoji": "…" }`, a Tape icon `{ "type": "graphic", "id": "star", "color": "blue" }`, or an uploaded icon `{ "type": "custom", "url": "…" }`. An uploaded icon is read-only and accepted only unchanged.

| Type | Main keys | Can be created | Children |
| --- | --- | --- | --- |
| `dashboard`, `form`, `record_layout` | `style.page_width`, `style.small_text`, `style.default_column_gap`, `style.floating_table_of_contents`. Form adds `data_source_app_id` and `submit_button_block_id` (read-only). Record layout adds `references_block_id` (read-only), `comments`, `activity`, `templates` (whether the record shows record templates), `references_display` (`always_shown`, `shown_after_creation`, `off`), `style.record_width` (`default`, `wide`, `extra_wide`). `style.page_width` is `small`, `medium` or `wide` on a form and `medium` or `full` on a record layout. On a dashboard, `full` uses the whole width and every other value shows the standard width | No (roots) | Content blocks |
| `text`, `heading_1` … `heading_4` | `rich_text`, `style.color`, `style.alignment` (`left`, `center`, `right`) | Yes | None |
| `toggle` | `rich_text` (the title), `style.color`, `style.heading` (`heading_1` … `heading_4`). See [Toggle](#toggle) | Yes | Content blocks, may be empty |
| `section` | `title`, `style.icon`, `style.heading`, `style.bold_title`, `style.border`, `style.color`, `style.wrap_title`, `style.default_state`. See [Section](#section) | Yes | Content blocks except a `section`, may be empty |
| `bulleted_list_item`, `numbered_list_item` | `rich_text`, `style.color`, `style.list_format`. A numbered item adds `style.list_start_index`. See [Lists](#lists) | Yes | Content blocks, may be empty |
| `callout` | `style.icon`, `style.color`. See [Callout](#callout) | No (the Tape app creates callouts) | Content blocks, may be empty |
| `box` | `style.border` (`none`, `default`, `light`, `soft`), `style.color` | Yes | Content blocks, may be empty |
| `group` | `style.border` (`none`, `default`, `bold`). A group never sits inside another group | Yes | Content blocks, may be empty |
| `column_list` | `style.column_gap` (`small`, `medium`, `large`), `style.column_wrap` (`wrap` or `no_wrap`, whether the columns stack on a narrow screen; unset means `wrap`, and a list with many columns stacks either way), [size keys](#size-keys) | Yes | At least two `column` blocks |
| `column` | `style.width_ratio`, the column's share of the row, above 0 and at most 1 | Yes | At least one content block |
| `tabs` | `style.display_mode` (`text_and_icon`, `text_only`, `icon_only`), `style.fallback_icon`, `style.color`, `style.border` | Yes | At least one `tab` |
| `tab` | `title` (rich text, short), `description` (short), `style.icon` | Yes | Content blocks, may be empty |
| `details_panel` | None, send `"details_panel": {}`. See [Details panel](#details-panel) | Yes, in a record layout's desktop tree | Content blocks, may be empty |
| `divider` | [Size keys](#size-keys) | Yes | None |
| `table_of_contents` | `style.color`, `style.include_tabs`, `style.include_questions`. See [Table of contents](#table-of-contents) | Yes | None |
| `image` | `image` (required), `caption`, `filename`, `link` (`{ url, title, icon }` or `{ app_id, title, icon }`), `style.aspect_ratio` (width divided by height), [size keys](#size-keys) and alignment keys | Yes | None |
| `embed` | `url` (required, `http` or `https`), `caption`, [size keys](#size-keys) and alignment keys | Yes | None |
| `link` | Exactly one of `url`, `app_id`, `record_id`. `title`, `icon`, `style.color` | Yes | None |
| `app_link` | Exactly one of `app_id`, `record_id`. `show_create_record_button`, `style.color` | Yes | None |
| `field` | `field_id`, or `create` instead. `display`, `label`, `sync_with_field`, `top_description`, `bottom_description`, `style` | Yes | None |
| `report` | `report_type`, `app_id`, `view_id`, `field_id`, `aggregation`, groupings, `comparison`, `title`, `caption`, `ignore_record_permissions`, `style` (with [size keys](#size-keys) and `alignment`) | Yes | None |
| `reference`, `references` | `relation_field_id`, `relation_app_id`, `display`, `label`, descriptions, `style` | Yes | None |
| `submit_button` | `label`, `color` (without the `_background` forms) | No (created with the form) | None |

**Images.** An image is `{ "type": "external", "external": { "url": "https://…" } }`, or an uploaded file `{ "type": "file_upload", "file_upload": { "id": "temporary-file-…" } }` with the handle from the [file upload](/docs/api/resource/file). An external image needs an `https` URL. Tape copies an uploaded image into its own storage. Reads then return `{ "type": "file", "file": { "url": "…" } }`, which a write accepts only unchanged.

**Links.** Link targets must be in your organization and visible to you. To move a link to another kind of target, clear the old one in the same request, for example `{ "record_id": 180528169, "app_id": null }`.

**Column widths.** The columns of a list divide its width in proportion to their `width_ratio`. In a new column list, columns sent without a ratio share equally whatever the given ratios leave of 1. When a column leaves a list, its ratio goes to the remaining columns in equal parts. When you move or restore a column into a list, every column of that list gets an equal share. If you create columns in an existing list, send a ratio for all of them or for none of them. Without ratios, every column of the list gets an equal share. With ratios, the new columns keep theirs and the other columns stay unchanged.

**Field blocks.** A field block shows one field. In a form, it must be a field of the form's data source. In a record layout, it must be a field of the layout's app. A tree holds at most one block per field.

- `display` is `required`, `always_shown`, `hidden_if_empty`, `shown_after_creation`, `view_only` or `always_hidden`. Date fields add `require_time`, and `range_date` fields also `require_end_date`. Calculation fields and fields that Tape fills in, such as created on or unique ID, take neither `required` nor `view_only`. Fields that Tape fills in don't take `hidden_if_empty` either, and a checklist can't be `required`.
- Instead of `field_id`, send `create: { field_type, config }` to create the field and its block in one atomic write. It takes the same field definitions as [Update an app](/docs/api/resource/app#update-an-app). The field is created in the form's data source or in the record layout's app.
- While `sync_with_field` is on, the block follows its field. It is `required` exactly when the field is, and it uses the field's name as its label, plus the field's icon and date requirements. A write that contradicts the field is refused with `invalid_combination`. A new field block has `sync_with_field` on in a record layout and off in a form.
- Turning `sync_with_field` on or off copies the field's current label, icon, date requirements and display into the block, for every key the request doesn't send. To keep a display such as `view_only`, send it in the same request.
- For every other key a request leaves out, a new field block gets what the Tape app gives it. It is `required` when the field is, `shown_after_creation` for a field that Tape fills in, and `always_shown` otherwise.
- Style keys are grouped by what they shape, the look, the label, the input, and the display options of each field type. A style key is accepted only for field types that have it. See [Style keys of a field block](#style-keys-of-a-field-block).
- The placeholder and the tooltip are style keys of the field block, not settings of the field. See [Placeholder and tooltip](#placeholder-and-tooltip).
- `top_description` and `bottom_description` show only while `style.show_top_description` and `style.show_bottom_description` are `true`. Both are off by default.
- Deleting a field block never deletes its field. To delete a field, use [Update an app](/docs/api/resource/app#update-an-app).
- The desktop tree of a database app's main record layout keeps a block for every field, and each of them follows its field. There, field blocks can't be deleted, and `sync_with_field: false` is refused. The block of a field that no longer exists can be deleted there.
- A block whose field no longer exists can still be updated, moved or deleted while it keeps its `field_id`. Reads report it in `validation_issues` with the code `not_found`.

**Report blocks.** A report shows a number or a chart computed over a team view of a database app in your organization. Reports sit on dashboards only.

- `report_type` is `number`, `pie_chart`, `doughnut_chart`, `bar_chart`, `line_chart` or `list`.
- `aggregation` is `count`, `count_not_empty`, `count_empty`, `percent_empty`, `percent_not_empty`, `sum`, `avg`, `median`, `min` or `max`. It must fit the field.
- A report created without a height or a width gets the size the Tape app gives a new report of its type. See [Size keys](#size-keys).
- A grouped report also takes `group_by_period`, `group_sorting` and more. See [Grouping and sorting of reports](#grouping-and-sorting-of-reports).
- `field_id` names the field the aggregation reads. A `count`, or a report without `aggregation`, that has no `field_id` reads the app's primary field, as a new report in the Tape app does. The aggregations `sum`, `avg`, `median`, `min` and `max` are refused without `field_id`, and so is every list or chart that ends up without a field.
- A list or a chart needs `group_by_field_id`. A number report compared with `data` needs `comparison.app_id` and `comparison.field_id`, and one compared with a `value` needs `comparison.value`.
- `comparison` takes `type` (`none`, `value`, `data`), `value`, `direction` (`default` measures the report's number against the comparison value, `reverse` the other way round), `difference_display` (`absolute`, `percent_change`, `percent_ratio`), `app_id`, `view_id`, `field_id` and `aggregation`.
- `view_id` must name a team view, not a private view.
- By default, a report counts only the records each viewer may see. With `ignore_record_permissions` set to `true`, it counts every record of its view for everyone. This needs **Full access** to the app and workspace admin rights in its workspace, and also in the workspace of the comparison app if the report has one.
- Tape checks these rights again when the report is restored, or when a write changes what the report reads or computes, such as its app, view, fields, aggregation or comparison. To make such a change without the rights, send `"ignore_record_permissions": false` in the same request. A new title or a move needs no extra rights.
- A report created through the API gets what the Tape app gives a new report for every key the request leaves out. Examples are a `medium` title size, the comparison settings, and a chart's labels and colors. It reads back with them. A key the request sends is kept.
- `style.title_size` is `no_title`, `small`, `medium` or `large`, and `style.border` is `none`, `default`, `light` or `soft`.
- `style.number` shapes the numbers of a number report and of a `list`. It takes `format` (`default`, `currency`, `compact`), `use_conditional_style`, and `positive`, `negative` and `neutral`. Each of these three takes `color` (a color name without the `_background` form), `icon`, `unit_location` (`auto`, `none`, `prefix`, `suffix`), `unit_label`, `show_placeholder` and `placeholder`. With `use_conditional_style` set to `true`, the color, icon and unit follow the value, `positive` above zero, `negative` below zero and `neutral` at zero. Otherwise those of `positive` apply. A number report also takes `alignment` (`left`, `center`, `right`), `size` (`text`, `heading_1`, `heading_2`, `heading_3`, `number_1`, `number_2`) and `precision` (`auto` or a whole number of decimals).
- `style.grouped` shapes lists and charts. Both take `precision`, `hide_empty_groups`, `show_others_group` and `show_group_icon`. A list adds `show_total_group`. Charts add `format`, `unit_location`, `unit_label`, `data_labels` (`none`, `show_values`, `show_percentages`, `show_group_names`), `group_color` (`multi_color_light`, `multi_color_solid`, `category_option_color` or a color name such as `blue`) and `hide_legend`. A doughnut chart adds `show_total_label`. Bar and line charts add `hide_axes`, `show_grid`, `show_axes_label`, `x_axis_label` and `y_axis_label`.
- `style.bar_chart` takes `orientation` (`vertical`, `horizontal`) and `sub_group_display` (`side_by_side`, `stacked`, `stacked_normalized_percent`). `style.line_chart` takes `begin_at_zero`, `x_axis_begin_at_zero` and `smooth_lines`.

**Reference blocks.** `reference` and `references` show the records of another database that point at the open record through a relation field. They sit in record layouts only. `relation_field_id` must be a relation field of another app that targets this app, and `relation_app_id` is that other app. When you create either block, `relation_field_id` is required. Leave out `relation_app_id` and Tape fills it in.

- `reference` shows the references of one relation field. `references` shows several, grouped by relation or by date (`style.grouping`, `reference` or `date`).
- `style.hide_new_references` decides whether `style.enabled_references` limits what a `references` block shows. Unset or `false`, the block shows every reference. With `true`, it shows only the ones listed in `enabled_references`, and none when that list is empty.
- `style.hide_new_date_groups` and `style.visible_date_groups` work the same way for the date groups. `visible_date_groups` lists `future`, `not_set` or a month such as `2027_01`.
- An entry of `style.enabled_references` is `{ app_id, relation_field_id }`. `style.date_fields` picks the date field per app with `{ app_id, field_id }`.
- `style.reference_sort` (`manual`, `alphabetic`, `reverse_alphabetic`) orders the relation groups, and `style.date_group_sort` (`newest_first`, `oldest_first`) the date groups. `style.reference_group_sorts` (`[{ relation_field_id, field_id, direction }]`) and `style.date_group_sorts` (`[{ date_group, field_id, direction }]`, with `future` or `past`) sort the records inside a group. `direction` is `asc` or `desc`.
- `style.show_empty_sections` set to `true` also shows relation groups without records. `style.hide_app_icon` hides the app icons.
- `sync_label` set to `true` on the references block of a record layout (`references_block_id`) keeps Tape's default label.
- `style.cardinality_limit` (`single` or `multi`) on a `reference` block sets whether people can pick one record or several.

### Toggle {#toggle}

A toggle shows its title next to a triangle that shows or hides the blocks inside it. Its children can be any content block, other toggles and column lists included. A toggle may be empty.

```json title="A toggle heading with a numbered list inside it"
{
  "type": "toggle",
  "key": "how",
  "toggle": {
    "rich_text": [
      {
        "type": "text",
        "text": {
          "content": "How we count"
        }
      }
    ],
    "style": {
      "heading": "heading_2"
    }
  },
  "children": [
    {
      "type": "numbered_list_item",
      "key": "step1",
      "numbered_list_item": {
        "rich_text": [
          {
            "type": "text",
            "text": {
              "content": "Every deal in the team view counts once."
            }
          }
        ]
      },
      "children": [
        {
          "type": "bulleted_list_item",
          "bulleted_list_item": {
            "rich_text": [
              {
                "type": "text",
                "text": {
                  "content": "Lost deals count too."
                }
              }
            ]
          }
        }
      ]
    },
    {
      "type": "numbered_list_item",
      "numbered_list_item": {
        "rich_text": [
          {
            "type": "text",
            "text": {
              "content": "Values are summed per stage."
            }
          }
        ]
      }
    }
  ]
}
```

- Without `style.heading`, a toggle is a toggle list. With it, it's a toggle heading whose title has the size of that heading. To switch between the two, update `style.heading`. `null` makes a toggle heading a toggle list again.
- A block never changes its type, so a `heading_1` … `heading_4` block doesn't become a toggle heading. Create a `toggle` with its text, move the blocks you want inside it, then delete the heading.
- Whether a toggle is open is kept for each person in their browser. Reads don't return it, and no write opens or closes a toggle.
- Deleting a toggle deletes the blocks inside it. To keep them, move them out first.

### Section {#section}

A section shows its icon and title in a head row with a chevron that shows or hides the blocks inside it. Its children can be any content block, toggles and column lists included, but never another section. A section may be empty.

```json title="A section with a small title that starts closed"
{
  "type": "section",
  "section": {
    "title": [{ "type": "text", "text": { "content": "Notes for the team" } }],
    "style": {
      "icon": { "type": "emoji", "emoji": "📌" },
      "heading": "small",
      "default_state": "collapsed"
    }
  },
  "children": [
    {
      "type": "text",
      "text": {
        "rich_text": [{ "type": "text", "text": { "content": "Shown while the section is open." } }]
      }
    }
  ]
}
```

| Key | Values |
| --- | --- |
| `title` | Rich text. A new section needs one, `[]` for an empty title. An update can't clear it with `null`, so send `[]`. |
| `style.icon` | An icon, as above. |
| `style.heading` | `heading_1` … `heading_4`, `small` or `text`. Without it, the title takes Tape's default style, which is text today. |
| `style.bold_title` | `true` shows the whole title in bold. `false` shows in bold only the text that is `bold` itself. Unset, the whole title shows in bold, unless a part of its text is `bold` itself. Then only that part does. |
| `style.border` | `none`, `divider`, `soft`, `light` or `default`. Unset means `none`. `divider` draws a line below the head row, and `soft`, `light` and `default` frame the whole section. |
| `style.color` | A color. A background color fills the whole section. |
| `style.wrap_title` | `false` cuts a title that's too long for one line. Unset means `true`. On a phone the title wraps in any case. |
| `style.default_state` | `expanded` or `collapsed`, how the section starts for a person who hasn't opened or closed it yet. Unset means `expanded`. |

- The title is part of the block, never a child block.
- A section never sits inside another section, at any depth. A create or a move that would put one there is refused with `placement_not_allowed`.
- Whether a section is open is kept for each person in their browser. Reads don't return it, and no write opens or closes a section.
- A block never changes its type. To turn a heading or a toggle into a section, create the section with its title, move the blocks inside it, then delete the old block.
- Deleting a section deletes the blocks inside it. To keep them, move them out first.

### Lists {#lists}

`bulleted_list_item` and `numbered_list_item` are one line of a list, with a bullet or a number in front of its text. A list item may hold children, any content block, so items can be nested in items of either type. A list item may be empty.

```json title="A numbered item with a bulleted item nested in it"
{
  "type": "numbered_list_item",
  "numbered_list_item": {
    "rich_text": [{ "type": "text", "text": { "content": "Every deal in the team view counts once." } }]
  },
  "children": [
    {
      "type": "bulleted_list_item",
      "bulleted_list_item": {
        "rich_text": [{ "type": "text", "text": { "content": "Lost deals count too." } }]
      }
    }
  ]
}
```

| Type | `style.list_format` | Other style keys |
| --- | --- | --- |
| `bulleted_list_item` | `disc`, `circle`, `square` | None |
| `numbered_list_item` | `numbers`, `letters`, `roman` | `style.list_start_index`, a whole number from 0. `null` clears it |

- The bullet and the number aren't part of the block. Tape works them out when it shows the list, from the order of the items and their `style.list_format`. Reads don't return them and no write sets them.
- Numbered items that follow each other in the same parent count from 1. Any other block between them starts a new count. `style.list_start_index` is the item's number, and the items behind it continue from it.
- A `style.list_format` also applies to the items behind it, until another item sets its own or another block ends the list. A numbered format also applies to every level of numbered items nested in it, a bullet only to its own level. Where no format applies, the nesting decides the style, and only items nested in an item of the same type count. Numbered items go numbers, then letters, then roman numerals. Bulleted items go disc, then circle, then square.
- The space between two list items is the smallest one. An item's own `style.spacing_bottom` shows once it's the last item of its list.
- Each type takes its own keys. `style.list_start_index` on a bulleted item is refused with `unknown_key`, and `style.list_format` takes only the values of its own type.
- A block never changes its type. To turn a `text` block into a list item, create the list item with the text, move the blocks you want inside it, then delete the old block.
- Deleting a list item deletes the blocks inside it.

### Table of contents {#table-of-contents}

A `table_of_contents` block lists the headings of the dashboard, form or record layout it sits in, wherever it sits, each entry linking to its heading. It has no content of its own, so its payload holds its style only.

- `style.color` is the color of the entries. A table of contents created without a color is created `gray`. Send `"color": "default"` for the normal text color.
- `style.include_tabs` also lists the tabs of all tabs blocks, each one level below the heading before it. Unset means `true`.
- `style.include_questions` also lists the field and reference blocks whose label is shown on top (`style.label_position: top`) in one of the `_question` label sizes. Unset means `true` on a form and `false` elsewhere.
- A toggle heading is listed as the heading of its level, open or closed. What a toggle or a list item holds is never listed.
- A section is listed one level below the heading before it, and the headings inside it are listed below it, also while it's closed.
- Headings and questions inside a record layout's details panel are never listed.

A root block's `style.floating_table_of_contents` sets the floating table of contents at the right edge of a dashboard, form or record. It has three switches, `show`, `include_tabs` and `include_questions`. `show` decides whether it is shown, and the two others decide what it lists, as above. Each switch is updated on its own. A switch you leave out keeps its value, and `null` sets it back to its start value (`show` `false`, `include_tabs` `true`, `include_questions` `true` on a form and `false` elsewhere). The floating table of contents and the table of contents blocks don't change each other's switches.

### Details panel {#details-panel}

A `details_panel` shows its children beside the record instead of below it. Send `"details_panel": {}`.

- It sits only directly in the root of a record layout's desktop tree, at most one per tree.
- It stays the root's last child. Tape moves it back behind blocks added after it.
- Every content block that may sit in the root may also sit in the details panel.
- A details panel carries no `rules`.
- Deleting it deletes its children. To keep them, move them into the root first.

### Callout {#callout}

You can read a callout, restyle it (its style and `rules`), fill it with blocks and delete it. You can't create, move or restore one, because only the Tape app creates callouts.

- The text of a callout is in the blocks inside it. Its own `rich_text` is empty, and a write that sends text there is refused.
- Deleting a callout, or a block that holds one, can't be undone through the API.
- Moving a block that holds a callout moves the callout with it.

### Size keys {#size-keys}

Column lists, dividers, images, embeds and reports take the size keys. `style.width` and `style.height` are in pixels. `style.fit_page_width` makes the block fill the width of its column. `style.full_width` makes it span the full width of the dashboard, form or record.

A report created without `style.height` gets the height the Tape app gives a new report of its type. One created without `style.width`, `style.fit_page_width` and `style.full_width` fills the width of the content, and one without `style.alignment` (`left`, `center`, `right`) is centered. When a write changes `report_type`, Tape raises a height that is too low for the new type, unless the same write sets the height. A height or width you send is kept. An embed created without a size also gets the size the Tape app gives a new embed.

```json title="A report with size keys"
{
  "type": "report",
  "report": {
    "report_type": "bar_chart",
    "app_id": 90217,
    "view_id": 189635,
    "field_id": 964966,
    "aggregation": "count",
    "group_by_field_id": 964967,
    "style": {
      "height": 300,
      "fit_page_width": true
    }
  }
}
```

### Style keys of a field block {#style-keys-of-a-field-block}

A field block takes these style keys under `field.style`. A key is accepted only for field types that have it.

| Group | Style keys |
| :-- | :-- |
| Look | `color`, `style_preset` (`raised`, `filled`, `outlined`, `borderless`, `custom`), `size` (`small`, `default`, `large`, `extra_large`, `extra_extra_large`; `small` for user, select and status fields only), `length` (`short`, `medium`, `long`, `extra_long`), `icon`, `show_icon`, `wrap_text` |
| Label | `label_position` (`none`, `icon_only`, `top`, `left`, `right`), `label_width` (width of the label column), `label_size` (`small`, `default`, `small_question`, `medium_question`, `large_question`), `label_style` (`light`, `normal`, `solid`, `strong`), `responsive_label_position` (`auto`, `top`, `left`, `right`, `icon_only`), `mobile_label_position` (`auto`, `top`, `left`, `right`, `icon_only`, `none`), `label_wrap` (wrap long labels), `label_uppercase` |
| Input | `input_style` (`minimal`, `raised`, `filled`, `outlined`, `borderless`), `active_style` (`light`, `solid`, `strong`, `glow`), `active_color` (`black`, `accent`, `brown`, `yellow`, `orange`, `green`, `blue`, `purple`, `pink`, `red`), `tooltip`, `tooltip_text`, `placeholder`, `placeholder_text`, `placeholder_icon`, `show_top_description`, `show_bottom_description` |
| Text | `text_layout` (`default`, `code`) |
| Select | `category_show_option_icons`, `category_layout` (`dropdown`, `inline`, `buttons`, `list`, `checkbox`), `category_dropdown_style` (`badges`, `text_only`). For `checkbox`, `category_checkbox_caption_text` and `category_checkbox_caption_icon` set the caption. They sit directly under `field`, not under `style` |
| People | `user_layout` (`dropdown`, `chips`), `user_style` (`badges`, `avatar_only`), `user_collapse_chips`, `user_member_visibility` (`all`, `compact`, `one_row`, `two_rows`, `three_rows`) |
| Files | `attachment_layout` (`gallery`), `attachment_show_large_drop_zone`, `attachment_default_for_paste`, `image_card_size` (`small`, `medium`, `large`, `full`), `image_card_fit` (`cover`, `contain`) |
| Location | `location_show_map`, `location_map_height` (`small`, `medium`, `large`, `extra_large`) |
| Phone, email, link | `phone_hide_labels`, `phone_hide_icon`, `email_hide_labels`, `email_hide_icon`, `link_layout` (`url`, `mention`, `bookmark`), `link_hide_labels`, `link_hide_icon` |
| Date | `date_format` (`auto`, `full_date`, `long_date`, `short_date`, `numeric`, `relative`, `slash_month_day_year`, `slash_day_month_year`, `dot_day_month_year`), `date_time_format` (`auto`, `hours_12`, `hours_24`) |
| Number | `number_colors` (`{ enabled, static_color, rules: [{ rule_id, color, value, comparison }] }`), also for calculation fields. `comparison` is `if_value_greater_than`, `if_value_greater_than_or_equal`, `if_value_smaller_than`, `if_value_smaller_than_or_equal`, `if_value_equals` or `if_value_not_equal`. With `enabled` set to `true`, the first matching rule decides the color. Otherwise `static_color` applies. All colors take the color names without the `_background` forms |
| Relation | `relation_layout` (`cards`, `list`, `dropdown`), `relation_card_layout` (`compact`, `list`, `two_columns`, `three_columns`, `four_columns`, `five_columns`), `relation_dropdown_layout` (`relation`, `select`), `relation_dropdown_size` (`default`, `small`), `relation_dropdown_style` (`badges`, `text_only`), `relation_allow_link`, `relation_allow_unlink`, `relation_allow_create`, `relation_open_records_in` (`center_peek`, `side_peek`, `full_page`), `relation_load_limit` (`5`, `10`, `25`, `50`, `100`), `relation_picker_sorting`, the `relation_hide_…` and `relation_show_…` switches, `relation_wrap_all_fields`, `relation_list_show_record_info`, `relation_dropdown_select_show_record_icon`, and the display lists per app, `relation_list_display`, `relation_cards_display`, `relation_dropdown_display`, `relation_picker_display` and `relation_nested_picker_display` (`[{ app_id, visible_field_ids, field_order }]`). Each entry of `relation_nested_picker_display` also needs `relation_field_id`. The list, cards and dropdown displays also take `full_line_field_ids` |
| Checklist | `checklist_display` (`{ sort_property, sort_direction, display_completed, assignee_filter, assignee_user_ids, assignee_includes_current_user, shown_properties }`). A write replaces the whole object, so send every key. `sort_property` is `manual`, `status`, `priority`, `title`, `access`, `due_date`, `assignee`, `last_modified_on` or `created_on`, `sort_direction` is `asc` or `desc`, `display_completed` is `none`, `past_day`, `past_week`, `past_month` or `all`, and `assignee_filter` is `all`, `unassigned`, `assigned` or `specific_users`. `shown_properties` holds `true` or `false` for `status`, `priority`, `access`, `due_date`, `assignee`, `description`, `links` and `files` |

This request wraps long labels and gives the input an outline:

```json title="PUT /v1/block/{block_id}"
{
  "field": {
    "style": {
      "label_position": "left",
      "label_wrap": true,
      "input_style": "outlined"
    }
  }
}
```

### Placeholder and tooltip {#placeholder-and-tooltip}

The placeholder and the tooltip live on the field block of a layout or form, not on the field. A `placeholder` key in the config of a field is ignored. To set them, update the field block:

- `style.placeholder` and `style.tooltip` choose what is shown. `default` is the standard text, `none` shows nothing and `custom` shows your own text.
- `style.placeholder_text` and `style.tooltip_text` hold your own text. They apply when `placeholder` or `tooltip` is `custom`.

```json title="PUT /v1/block/{block_id}"
{
  "field": {
    "style": {
      "placeholder": "custom",
      "placeholder_text": "e.g. 25000",
      "tooltip": "custom",
      "tooltip_text": "Your budget in euros"
    }
  }
}
```

### Category as dropdown {#category-as-dropdown}

A category field and a status field show as a dropdown on a form or record layout when the field block has `style.category_layout` set to `dropdown`. The other values are `inline`, `buttons`, `list` and `checkbox`.

```json title="PUT /v1/block/{block_id}"
{
  "field": {
    "style": {
      "category_layout": "dropdown"
    }
  }
}
```

### Grouping and sorting of reports {#grouping-and-sorting-of-reports}

A grouped report takes these keys next to `group_by_field_id`:

- `group_by_period` is `day`, `week`, `month`, `year`, `quarter`, `weekday`, `quarter_of_year` or `month_of_year`. It applies when the report groups by a date field or by a calculation whose result is a date. On any other grouping, every period except `day` is refused. `sub_group_by_period` refuses `day` there too.
- A report can group by a select, status, user, relation or date field, and by created by, last modified by, created on and last modified on. It can group by a calculation field only if its result is a date.
- `group_by_status_means_completed` set to `true` groups a status field by completed and not completed instead of by status. `sub_group_by_status_means_completed` does the same for the second grouping.
- `sub_group_by_field_id` and `sub_group_by_period` add a second grouping.
- `group_limit` with `group_limit_direction` (`top` or `bottom`) sets how many groups the report keeps. `top` keeps the groups with the highest values, `bottom` the ones with the lowest. `group_sorting` orders the kept groups and doesn't change which ones are kept.
- `include_empty_records` sets whether records without a value form a group.
- `group_sorting` sets the order of the groups. It is `date_asc`, `date_desc`, `category_option_position`, `category_label_alphabetical`, `category_label_reverse_alphabetical`, `user_name_alphabetical`, `user_name_reverse_alphabetical`, `aggregation_value_asc` or `aggregation_value_desc`.

```json title="A bar chart with the three biggest stages"
{
  "type": "report",
  "report": {
    "report_type": "bar_chart",
    "app_id": 90217,
    "view_id": 189635,
    "field_id": 964965,
    "aggregation": "sum",
    "group_by_field_id": 964967,
    "group_limit": 3,
    "group_limit_direction": "top",
    "include_empty_records": false,
    "group_sorting": "aggregation_value_desc"
  }
}
```

### Icons on a report {#icons-on-a-report}

`style.title_icon` takes an icon, for example `{ "type": "graphic", "id": "star", "color": "blue" }`, and `style.show_title_icon` shows or hides it. A number report has an icon for each tone, `style.number.neutral.icon`, `style.number.negative.icon` and `style.number.positive.icon`.

```json title="A report with an icon"
{
  "type": "report",
  "report": {
    "report_type": "number",
    "app_id": 90217,
    "view_id": 189635,
    "field_id": 964965,
    "aggregation": "sum",
    "style": {
      "title_icon": {
        "type": "graphic",
        "id": "star",
        "color": "blue"
      },
      "show_title_icon": true
    }
  }
}
```

## Where blocks may sit

Dashboards, forms and record layouts each accept the block types that Tape offers there. In the last column, *a container* means the root, a `column`, `box`, `group`, `toggle`, `section`, a list item, a `tab`, the `details_panel` or a `callout`.

| Block type | Dashboard | Form | Record layout | May sit under |
| --- | --- | --- | --- | --- |
| `text`, `heading_1` … `heading_4`, `divider`, `table_of_contents` | Yes | Yes | Yes | A container |
| `image`, `embed`, `link`, `app_link` | Yes | Yes | Yes | A container |
| `box`, `toggle`, `bulleted_list_item`, `numbered_list_item`, `tabs`, `column_list` | Yes | Yes | Yes | A container |
| `group` | Yes | Yes | Yes | A container, but never inside another `group` at any depth |
| `section` | Yes | Yes | Yes | A container, but never inside another `section` at any depth |
| `column` | Yes | Yes | Yes | A `column_list` only |
| `tab` | Yes | Yes | Yes | A `tabs` only |
| `details_panel` | No | No | Desktop tree | The root only, at most one, as its last child |
| `report` | Yes | No | No | A container |
| `field` | No | Yes | Yes | A container |
| `reference`, `references` | No | No | Yes | A container |
| `callout` | No | No | No | Never created, moved or restored. A stored callout is read, updated and deleted |

A block in the wrong place is refused with `placement_not_allowed`. Both trees of a record layout accept the same blocks, except the details panel, which only the desktop tree has.

## Change blocks safely

| What you want | How |
| --- | --- |
| Save all changes or none | Every write is all or nothing. To make several changes as one, send them as a [batch](/docs/api/resource/block/batch-update-blocks). If one command is refused, nothing is saved. |
| Never overwrite someone else's change | Send `if_version`. If the block changed since you read it, the write is refused with `409`. See [Versions](#versions). |
| Undo a delete | Restore the block, in its old place if you want. See [Delete and restore](#delete-and-restore). |
| Keep a client from giving people access, or from deleting what can't be restored | Send `reject_access_widening=true`. See [Reject access widening](/docs/api/resource/block/batch-update-blocks#reject-access-widening). |
| Keep a client from deleting fields and options | Send `reject_deletions=true` to [Update an app](/docs/api/resource/app#reject-deletions). `reject_access_widening` doesn't stop these deletions. |

### Delete and restore {#delete-and-restore}

Deleting a block deletes the blocks inside it too. Keep the response, because no read lists deleted blocks.

| Endpoint | What you get back | Where a restored block goes |
| --- | --- | --- |
| [Delete a block](/docs/api/resource/block/delete-a-block) and [Restore a block](/docs/api/resource/block/restore-a-block) | The deleted block | To the end of its parent |
| `delete` and `restore` in a [batch](/docs/api/resource/block/batch-update-blocks#delete-and-restore-in-place) | The deleted block and its `position` | To its old place, if you send that `position`. Otherwise to the end of its parent |

- Column widths aren't restored. When a column comes back, all columns of its list get an equal share.
- A restore is refused while the parent is deleted, or when the restored blocks would break a rule, for example a second block for one field.
- A callout can't be restored, and neither can a block that holds one.
- A report that ignores record permissions comes back only if you hold the [rights for that setting](#block-types).

## Versions

A block's `version` goes up whenever the block changes. That includes two changes Tape makes as part of another write. One is the parent of a block that is created, moved in or out, deleted or restored. The other is the columns whose width ratio Tape rebalances. A write's response shows only the blocks you created or changed, so read a block again before you send its `version` as `if_version`. A block's `version` doesn't move when something below it changes.

`if_version` on [Update a block](/docs/api/resource/block/update-a-block), [Move a block](/docs/api/resource/block/move-a-block) and the `update`, `move` and `delete` commands of a [batch](/docs/api/resource/block/batch-update-blocks) refuses the write if the block's `version` changed since you read it. Nothing is saved. The response is `409` with `error_code` `dev_api_conflict`, and its `errors` list has an item with the code `version_conflict`:

```json title="Response"
{
  "status_code": 409,
  "endpoint": "/v1/block/a14324f0-d0db-4428-975b-9a6fb07f9fc3/move",
  "error_code": "dev_api_conflict",
  "error_message": "The request conflicts with the current state (1 error): /if_version: Block 'a14324f0-d0db-4428-975b-9a6fb07f9fc3' is at version 3, not 1: it changed since you read it. Read it again and retry.",
  "errors": [
    {
      "pointer": "/if_version",
      "code": "version_conflict",
      "message": "Block 'a14324f0-d0db-4428-975b-9a6fb07f9fc3' is at version 3, not 1: it changed since you read it. Read it again and retry."
    }
  ]
}
```

Read the block again and decide whether to retry.

- `if_version` in a batch is compared with the version the block had when the batch started. One stale version refuses the whole batch.
- [Delete a block](/docs/api/resource/block/delete-a-block) takes no `if_version`. To delete a block only if it didn't change, use the `delete` command of a batch.
- `if_version` covers that one block, not the blocks inside it. To delete a block only if nothing in it changed, send one batch that deletes the block first and then every block below it, each with its own `if_version`. If a block below it is deleted first, restoring the block later brings it back without that one. Deleting a block that an earlier command already deleted changes nothing.
- The `409` comes only if the stale version is the first problem Tape finds. A request that is also wrong in another way returns `400` first.

## Errors

A request that fails validation returns `400` with the usual keys plus an `errors` list:

```json title="Response"
{
  "status_code": 400,
  "endpoint": "/v1/block/75ca07ee-bf66-4c3d-b8df-d4fd54a8f301/children",
  "error_code": "dev_api_validation",
  "error_message": "The request is invalid (1 error): /children/0/parent: A section block cannot be placed inside another block of that kind.",
  "errors": [
    {
      "pointer": "/children/0/parent",
      "code": "placement_not_allowed",
      "message": "A section block cannot be placed inside another block of that kind."
    }
  ]
}
```

- `pointer` is a JSON Pointer into the request body. `""` means the whole body. A query parameter is named like a top-level key, for example `/platform`.
- `code` is stable. If you get a code you don't know, treat it like `invalid_value`, because new codes may be added.
- A response lists only the first errors.
- Tape checks a request in stages, first the shape of the body, then the commands against the current blocks, then every block the write changes. A response lists the errors of the first stage that fails, so a fixed request can return another `400` with new errors.
- A block, app, field, view, record, user or user group you can't see is reported like one that doesn't exist. Inside a body that is `not_found`, and for an ID in the path it is `404`.
- A request sent with `reject_access_widening=true` that would give people more access, or delete what the API can't restore, returns `400` with `error_code` `dev_api_access_widening_rejected`. Each `errors` item has the code `operation_not_allowed`. See [Reject access widening](/docs/api/resource/block/batch-update-blocks#reject-access-widening).
- A stale `if_version` returns `409`. See [Versions](#versions).

| Code | Meaning |
| --- | --- |
| `missing_key` | A required key is missing. |
| `unknown_key` | The key isn't part of the request at this position. |
| `read_only_key` | The key is returned by reads but can't be written, for example `version`. |
| `invalid_type` | The value has the wrong JSON type. |
| `invalid_enum_value` | The value isn't one of the allowed values. |
| `invalid_format` | The string doesn't have the required format, for example an ID, a date or a color. |
| `invalid_url` | The URL is malformed, uses a scheme that isn't allowed here, or contains credentials. |
| `too_short`, `too_long` | The string is shorter or longer than allowed. |
| `too_few_items`, `too_many_items` | The list has fewer or more entries than allowed. |
| `too_small`, `too_large` | The number is below the minimum or above the maximum. |
| `duplicate_value` | A value that may appear only once appears more than once, for example a `key` used twice. |
| `invalid_combination` | Keys that exclude each other were sent together, a required one of several keys is missing, or a value contradicts the field a field block follows. |
| `limit_exceeded` | The request or its result would exceed a limit. See [Limits](#limits). |
| `not_found` | The referenced item doesn't exist, or you can't see it. |
| `invalid_reference` | The referenced item exists but can't be used here, for example a field of another app or a private view. |
| `placement_not_allowed` | This block type can't sit under this parent, or not in a dashboard, form or record layout of this kind. See [Where blocks may sit](#where-blocks-may-sit). |
| `operation_not_allowed` | The change isn't allowed on this target or in its current state, for example deleting a root. |
| `version_conflict` | The block changed since you read it (returned with `409`). |
| `invalid_value` | The value is well formed but not acceptable here. `message` explains why. |

### Stored blocks that break a rule

Dashboards, forms and record layouts built in Tape may hold blocks that break a rule of the API. Reads return them as they are, with a `validation_issues` list (`[{ code, message, pointer }]`, where the pointer goes into the block). A write can never make a block worse. Every block it changes must be valid afterwards, and blocks it doesn't touch never block it.

Some values that Tape stored itself are refused only when a write sets or changes them, for example a report's private view. Send them back unchanged and the write passes.

In rare cases a stored tree has more than one root block, or holds a block of another tree. You can read it, but every write is refused with `operation_not_allowed`. Edit it in the Tape app, or ask Tape support to repair it.

## Limits

| Limit | Value |
| --- | --- |
| Request body | Limited in size. A larger body is refused with `400` |
| New blocks per request | Limited. Split a very large tree into several requests |
| Live blocks per tree | Limited, the root included. Deleted blocks don't count |
| Nesting depth | Blocks can be nested. A column list and its column count as two levels. Very deep nesting is refused with `400` |
| Entries per list | Limited. Lists of field IDs allow more |
| Characters per rich text item and per URL | Limited |
| Condition groups in a rule | Can be nested. Very deep nesting is refused with `limit_exceeded` |
| Record layouts per app | Limited |
| Children per page | `limit` up to the maximum, which is also the default |
| Errors per response | Limited, the first errors are returned |
| URL schemes | Embeds `http`, `https`. Images `https`. Links `http`, `https`, `mailto`, `tel` |

A request that breaks a limit is refused with `400`, and its error message names the limit. Nothing of it is saved.

Each block request has a flat rate limit cost, whatever the number of blocks or commands. Block requests cost more than a default request, and a write costs more than a read. The `X-Retry-Cost` header shows the cost of every request. See [Request limits](/docs/api/request-limits).

There is no idempotency key and no dry run. Every write is atomic, so after a timeout, read the blocks back before you retry.

## Webhooks

There is no separate block webhook. When blocks change, their app counts as changed, which fires the app's existing [`app.update` webhook](/docs/api/resource/webhook). These calls are throttled per app. The payload doesn't say what changed, so read the blocks you care about again.

Don't count on one call per change. Several changes can arrive as one call, and in rare cases a change isn't reported at all. If your integration must not miss a change, also read the blocks again from time to time.

## Next steps

- [Append block children](/docs/api/resource/block/append-block-children): build a dashboard, form or record layout block by block.
- [Batch update blocks](/docs/api/resource/block/batch-update-blocks): change many blocks as one change, and restore a block in its old place.
- [App](/docs/api/resource/app#create-an-app): create a dashboard or form app and change its form settings.
- [Record layout](/docs/api/resource/record-layout): create and manage the record layouts of a database app.
- [View](/docs/api/resource/view): create the team view a report reads.
- [File](/docs/api/resource/file): upload an image for an image block.
- [Capabilities](/docs/api/capabilities): what `apps:read` and `apps:edit` allow.
