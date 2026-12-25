---
id: record-layout
title: Record layout (beta)
sidebar_label: Overview
description: Create, read, change, delete, pin and assign the record layouts of a database app.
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

<AnchorRedirect map={{"create-a-record-layout": "/docs/api/resource/record-layout/create-a-record-layout", "retrieve-a-record-layout": "/docs/api/resource/record-layout/retrieve-a-record-layout", "retrieve-record-layouts": "/docs/api/resource/record-layout/retrieve-record-layouts", "update-a-record-layout": "/docs/api/resource/record-layout/update-a-record-layout", "delete-a-record-layout": "/docs/api/resource/record-layout/delete-a-record-layout", "set-the-default-record-layout": "/docs/api/resource/record-layout/set-the-default-record-layout", "pin-a-record-layout": "/docs/api/resource/record-layout/pin-a-record-layout", "unpin-a-record-layout": "/docs/api/resource/record-layout/unpin-a-record-layout", "retrieve-assignments": "/docs/api/resource/record-layout/retrieve-assignments", "add-assignments": "/docs/api/resource/record-layout/add-assignments", "remove-a-user-assignment": "/docs/api/resource/record-layout/remove-a-user-assignment", "remove-a-user-group-assignment": "/docs/api/resource/record-layout/remove-a-user-group-assignment", "remove-a-role-assignment": "/docs/api/resource/record-layout/remove-a-role-assignment"}} />

Use these endpoints to create, read, change, delete, pin and assign the record layouts of a database app.

A *record layout* arranges how a record of a database app looks when it opens. Every database app has a **main layout**, whose desktop tree holds a block for every field of the app. Other layouts arrange a selection of fields. Each layout has two block trees, one for `desktop` and one for `mobile`. You read and edit their blocks with the [Block resource](/docs/api/resource/block). Both trees take the same blocks, except the details panel, which only the desktop tree takes.

:::caution Beta
The record layout endpoints are in beta and open to every account. Record layouts in the Tape app are not in beta. Changes stay additive under `/v1`, so new keys and values may still be added.
:::

:::info Which capability do I need?
Endpoints that read record layouts need `apps:read`. Endpoints that change them need `apps:edit`. See [Capabilities](/docs/api/capabilities).
:::

## Access

- Reading needs view access to the app. Writing needs **Full access** to the app. If you can see the app but don't have full access, a write returns `403`.
- A layout or app you can't see returns `404`, the same as one that doesn't exist.
- Only database apps have record layouts. A dashboard or form app returns `400` at `/app_id`.
- These endpoints work with a personal access token, an OAuth access token or an existing user API key, the credentials that act as a user. Automation API keys are refused with `400`, for reads too.
- Reads and changes of record layouts cost more of your request budget than a plain request. See [Request limits](/docs/api/request-limits).

## The record layout object

```json title="Record layout"
{
  "record_layout_id": "c2af6e5e-d767-412f-b718-c592baaa5f97",
  "app_id": 90216,
  "name": "Sales view",
  "icon": {
    "type": "graphic",
    "id": "star",
    "color": "blue"
  },
  "position": 1,
  "is_main": false,
  "is_default": false,
  "pinned_position": null,
  "mobile_layout_mode": "auto",
  "settings": {
    "record_width": "wide",
    "page_width": "full",
    "small_text": false,
    "comments": true,
    "activity": true,
    "templates": true,
    "references_display": "always_shown",
    "floating_table_of_contents": {
      "show": false,
      "include_tabs": true,
      "include_questions": false
    }
  },
  "root_block_ids": {
    "desktop": "9732fc3d-c39f-41e1-a50f-01ecf075030f",
    "mobile": "341132b6-aa6c-454b-8af0-872a3ac37d2f"
  }
}
```

| Property | Type | Description | Example value |
| --- | --- | --- | --- |
| `record_layout_id` | `string` | The record layout ID. | `"c2af6e5e-d767-412f-b718-c592baaa5f97"` |
| `app_id` | `number` | The database app the layout belongs to. | `90216` |
| `name` | `string` \| `null` | The layout's name. `null` for the main layout, which can't be renamed. | `"Sales view"` |
| `icon` | `object` \| `null` | The layout's icon, a graphic or an emoji icon. See [Icon](/docs/api/resource/icon). `null` without an icon. | `{ "type": "graphic", "id": "star", "color": "blue" }` |
| `position` | `number` | Orders the app's layouts, lower first. Unique among the app's layouts. | `1` |
| `is_main` | `boolean` | `true` for the main layout. It can't be renamed or deleted. | `false` |
| `is_default` | `boolean` | `true` if records of the database app open with this layout, unless another layout is assigned to the viewer. | `false` |
| `pinned_position` | `number` \| `null` | Orders the pinned layouts. `null` for a layout that isn't pinned. | `null` |
| `mobile_layout_mode` | `string` | How the layout looks on a phone. See [Mobile layout mode](#mobile-layout-mode). | `"auto"` |
| `settings` | `object` | The settings of the layout. See [Settings](#settings). | |
| `root_block_ids` | `object` | `desktop` and `mobile`, the root blocks of the two trees. | |

### Settings

`settings` are the settings of the desktop tree's root block. Every key below is present in every read.

| Setting | Type | Description |
| --- | --- | --- |
| `record_width` | `string` | `default`, `wide` or `extra_wide`. |
| `page_width` | `string` | `medium` or `full`. |
| `small_text` | `boolean` | Whether the record uses small text. |
| `comments` | `boolean` | Whether the record shows comments. |
| `activity` | `boolean` | Whether the record shows its activity. |
| `templates` | `boolean` | Whether creating a record with this layout offers the app's record templates. |
| `references_display` | `string` | When the record shows its references: `always_shown`, `shown_after_creation` or `off`. |
| `floating_table_of_contents` | `object` | The table of contents at the right edge of the record, with three switches. `show` decides whether the record shows it. `include_tabs` also lists the tabs of tabs blocks with their headings. `include_questions` also lists the field and reference blocks whose label is shown on top in a question size. Headings in the details panel are never listed. |

When you write `floating_table_of_contents`, each switch is written on its own. A switch you leave out keeps its value.

### Mobile layout mode

| Value | What phones show |
| --- | --- |
| `auto` | The desktop tree, with its layout and field styles adapted for the phone. |
| `keep_styles` | The desktop tree, adapted for the phone. Its field styles stay as set. |
| `custom` | The layout's own mobile tree, `root_block_ids.mobile`. |

Switching to `custom` stores the mode only. While the mobile tree holds no blocks, phones keep showing the desktop tree, adapted as with `auto`. Once you add blocks to the mobile tree with [Append block children](/docs/api/resource/block/append-block-children), phones show it. Switching back keeps the mobile tree. With `custom`, the mobile tree's root block carries its own settings.

## Assignments and pins

An *assignment* makes a layout the one that records of its app open with for its targets. A target is a user, a user group or a role.

```json title="Targets"
[
  {
    "type": "user",
    "user_id": 505702
  },
  {
    "type": "user_group",
    "user_group_id": 3
  },
  {
    "type": "role",
    "role": "guests"
  }
]
```

| Target | Key | Who it applies to |
| --- | --- | --- |
| `user` | `user_id` | One user of your organization. |
| `user_group` | `user_group_id` | Only the people whose **main group** it is. Extra groups don't count, and guests never get a group's layout. To see who has a group as main group, read `membership_type` with [Retrieve user groups](/docs/api/resource/user-group/retrieve-user-groups). |
| `role` | `role` | `guests` for guests of your organization, `visitors` for visitors of a shared record. |

Each target has at most one layout per app. Assigning a target to a second layout of the app moves it there. Tape picks the layout a record opens with in this order:

1. For a user, the layout assigned to the user.
2. For a member, the layout assigned to their main user group. For a guest of the organization, the layout assigned to `guests`.
3. The app's default layout. It applies to everyone without an assigned layout.

A visitor of a shared record gets the layout assigned to `visitors`, or else the app's default layout.

If someone picks another layout in the layout switcher, records of the app open with it on that device. This lasts until the layout is no longer offered to them or the layout chosen by the order above changes.

An assignment decides which layout a record opens with. It doesn't change what anyone may see or edit.

A *pinned* layout is offered to every member and every guest of the organization in the layout switcher of a record. `pinned_position` orders the pinned layouts. Deleting a layout removes its assignments. Guests of the organization only read the targets that concern them, and they can't change assignments.

<Link id="remove-an-assignment" />

- [Pin a record layout](/docs/api/resource/record-layout/pin-a-record-layout) and [Unpin a record layout](/docs/api/resource/record-layout/unpin-a-record-layout).
- [Retrieve assignments](/docs/api/resource/record-layout/retrieve-assignments) and [Add assignments](/docs/api/resource/record-layout/add-assignments).
- Remove a [user](/docs/api/resource/record-layout/remove-a-user-assignment), a [user group](/docs/api/resource/record-layout/remove-a-user-group-assignment) or a [role](/docs/api/resource/record-layout/remove-a-role-assignment).
- [Retrieve user groups](/docs/api/resource/user-group/retrieve-user-groups): find the `user_group_id` of a group.

## Limits

- An app holds a limited number of record layouts. Creating one more than the limit returns `400` with `limit_exceeded`.
- The limits of the Block resource apply to the blocks of a layout. See [Limits](/docs/api/resource/block#limits).

## Errors

Record layout endpoints report validation errors in the same format as the Block resource, so `400` with an `errors` list of `{ pointer, code, message }`. This is what deleting the main layout returns:

```json title="Response"
{
  "status_code": 400,
  "endpoint": "/v1/record-layout/a9a6ce8e-185b-4ed5-bd02-cecd3805b0b8",
  "error_code": "dev_api_validation",
  "error_message": "The request is invalid (1 error): /record_layout_id: The main layout cannot be deleted.",
  "errors": [
    {
      "pointer": "/record_layout_id",
      "code": "operation_not_allowed",
      "message": "The main layout cannot be deleted."
    }
  ]
}
```

See [Errors](/docs/api/resource/block#errors) for every code.

:::info What can the Tape MCP Server do with record layouts?
The Tape MCP Server creates a layout, changes its settings and makes it the default, with its tool `tape-update-record-layout`. Assigning, pinning and deleting a layout work in Tape or with these endpoints. See [Supported tools](/docs/mcp/supported-tools).
:::

## Next steps

- [Create a record layout](/docs/api/resource/record-layout/create-a-record-layout): add a layout with its first blocks.
- [Retrieve record layouts](/docs/api/resource/record-layout/retrieve-record-layouts): list the layouts of an app.
- [Block](/docs/api/resource/block): read and edit the blocks of a layout's trees.
- [Add assignments](/docs/api/resource/record-layout/add-assignments): choose who opens records with a layout.
- [Retrieve user groups](/docs/api/resource/user-group/retrieve-user-groups): find the groups you can assign a layout to.
- [Capabilities](/docs/api/capabilities): what `apps:read` and `apps:edit` allow.
