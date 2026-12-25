---
id: create-a-record-layout
title: Create a record layout
sidebar_label: Create a record layout
description: "Create a record layout in a database app, optionally with the first blocks of its desktop tree."
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';
import Link from '@docusaurus/Link';

Use this endpoint to create a record layout in a database app. It can include the first blocks of its desktop tree.

<EndpointBadge method="POST" url="https://api.tapeapp.com/v1/record-layout/app/{app_id}" />

The example creates the layout "Sales view" in the database app `90216`. It shows the single select field `964961` and the number field `964959` side by side under a heading.

<Tabs defaultValue="curl">

<TabItem value="curl" label="cURL">
<ContextCodeBlock language="shell" title='Request'>
{`curl -X POST #BASE_URL/v1/record-layout/app/90216 \\
  -H "Authorization: Bearer $TAPE_TOKEN" \\
  -H "Content-Type: application/json" \\
  --data '{
    "name": "Sales view",
    "icon": { "type": "graphic", "id": "star", "color": "blue" },
    "mobile_layout_mode": "auto",
    "settings": {
      "record_width": "wide",
      "page_width": "full",
      "small_text": false,
      "comments": true,
      "activity": true,
      "templates": true,
      "references_display": "always_shown"
    },
    "children": [
      {
        "type": "heading_2",
        "heading_2": {
          "rich_text": [
            { "type": "text", "text": { "content": "Deal" } }
          ]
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
              { "type": "field", "key": "stage", "field": { "field_id": 964961 } }
            ]
          },
          {
            "type": "column",
            "column": {},
            "children": [
              {
                "type": "field",
                "key": "amount",
                "field": {
                  "field_id": 964959,
                  "style": { "label_position": "left", "size": "large" }
                }
              }
            ]
          }
        ]
      }
    ]
  }'
`}
</ContextCodeBlock>
</TabItem>

<TabItem value="json" label="JSON">

```json title="Request"
{
  "name": "Sales view",
  "icon": {
    "type": "graphic",
    "id": "star",
    "color": "blue"
  },
  "mobile_layout_mode": "auto",
  "settings": {
    "record_width": "wide",
    "page_width": "full",
    "small_text": false,
    "comments": true,
    "activity": true,
    "templates": true,
    "references_display": "always_shown"
  },
  "children": [
    {
      "type": "heading_2",
      "heading_2": {
        "rich_text": [
          {
            "type": "text",
            "text": {
              "content": "Deal"
            }
          }
        ]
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
              "type": "field",
              "key": "stage",
              "field": {
                "field_id": 964961
              }
            }
          ]
        },
        {
          "type": "column",
          "column": {},
          "children": [
            {
              "type": "field",
              "key": "amount",
              "field": {
                "field_id": 964959,
                "style": {
                  "label_position": "left",
                  "size": "large"
                }
              }
            }
          ]
        }
      ]
    }
  ]
}
```

</TabItem>
</Tabs>

The request returns `201`.

```json title="Response"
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
  },
  "block_ids_by_key": {
    "stage": "92f68a29-dd11-4618-ae90-b9242b149d1d",
    "amount": "eea91e02-cfc1-47d9-b0ba-e0c5ead9949f"
  }
}
```

The response is the new [record layout object](/docs/api/resource/record-layout#the-record-layout-object) plus `block_ids_by_key`, which maps every `key` you sent to the new block's ID.

**General behavior**

- `children` are the first blocks of the desktop tree. Nest them like in [Append block children](/docs/api/resource/block/append-block-children). Every `column` sits in a `column_list`.
- Tape creates both root blocks and the references block of each tree itself.
- The layout and its blocks are created in one write. If a block is refused, nothing is created.
- Without `position`, the layout goes after the app's last layout. A `position` that another layout of the app has returns `400` with `duplicate_value` at `/position`.
- Settings you leave out take their defaults: `record_width` is `default`, `page_width` is `full`, `small_text`, `comments`, `activity` and `templates` are `true`, and `references_display` is `shown_after_creation`. The floating table of contents is off, with `include_tabs` set to `true` and `include_questions` to `false`.
- If the app has no main layout yet, Tape creates it first.
- Tape creates the layout only for database apps. A dashboard or form app returns `400` at `/app_id`.
- An app holds a limited number of record layouts. Creating one more than the limit returns `400` with `limit_exceeded`.
- To make phones show their own tree, send `"mobile_layout_mode": "custom"` and add blocks to `root_block_ids.mobile`. See [Mobile layout mode](/docs/api/resource/record-layout#mobile-layout-mode).

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or an existing user API key. Automation API keys are refused.

**Path parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `app_id` | `integer` | Required. ID of the database app. |

**Query parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `reject_access_widening` | `boolean` | Default `false`. Accepted so a client can send it on every write, as on [Batch update blocks](/docs/api/resource/block/batch-update-blocks). Creating a record layout refuses nothing with it today. |

**Body parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `name` | `string` | Required. Name of the layout, not blank. |
| `icon` | `object` | Icon of the layout, a graphic or an emoji icon. See [Icon](/docs/api/resource/icon). |
| `position` | `integer` | Position among the app's layouts, a whole number from `0`. Default: after the last layout. |
| `settings` | `object` | The settings that differ from the defaults. See [Settings](/docs/api/resource/record-layout#settings). |
| `mobile_layout_mode` | `string` | `auto`, `keep_styles` or `custom`. Default: `auto`. |
| `children` | `array` | The first blocks of the desktop tree. See [Block](/docs/api/resource/block). |

## Next steps

- [Set the default record layout](/docs/api/resource/record-layout/set-the-default-record-layout): let records open with the new layout.
- [Add assignments](/docs/api/resource/record-layout/add-assignments): let some users, user groups or roles open records with it.
- [Batch update blocks](/docs/api/resource/block/batch-update-blocks): change the blocks of the layout.
- [Record layout](/docs/api/resource/record-layout): the record layout object.
