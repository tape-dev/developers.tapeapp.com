---
id: update-a-record-layout
title: Update a record layout
sidebar_label: Update a record layout
description: "Change a layout's name, icon, position, settings or mobile layout mode."
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';
import Link from '@docusaurus/Link';

Use this endpoint to change a layout's name, icon, position, settings or mobile layout mode.

<EndpointBadge method="PUT" url="https://api.tapeapp.com/v1/record-layout/{record_layout_id}" />

The example renames the layout to "Sales" and shows the floating table of contents. Its mobile layout mode is already `custom`.

<Tabs defaultValue="curl">

<TabItem value="curl" label="cURL">
<ContextCodeBlock language="shell" title='Request'>
{`curl -X PUT #BASE_URL/v1/record-layout/c2af6e5e-d767-412f-b718-c592baaa5f97 \\
  -H "Authorization: Bearer $TAPE_TOKEN" \\
  -H "Content-Type: application/json" \\
  --data '{
    "name": "Sales",
    "settings": {
      "floating_table_of_contents": { "show": true }
    }
  }'
`}
</ContextCodeBlock>
</TabItem>

<TabItem value="json" label="JSON">

```json title="Request"
{
  "name": "Sales",
  "settings": {
    "floating_table_of_contents": {
      "show": true
    }
  }
}
```

</TabItem>
</Tabs>

```json title="Response"
{
  "record_layout_id": "c2af6e5e-d767-412f-b718-c592baaa5f97",
  "app_id": 90216,
  "name": "Sales",
  "icon": {
    "type": "graphic",
    "id": "star",
    "color": "blue"
  },
  "position": 1,
  "is_main": false,
  "is_default": false,
  "pinned_position": null,
  "mobile_layout_mode": "custom",
  "settings": {
    "record_width": "wide",
    "page_width": "full",
    "small_text": false,
    "comments": true,
    "activity": true,
    "templates": true,
    "references_display": "always_shown",
    "floating_table_of_contents": {
      "show": true,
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

The response is the updated [record layout object](/docs/api/resource/record-layout#the-record-layout-object). `include_tabs` and `include_questions` keep their values, because the request left them out.

## Give phones their own layout

Send `"mobile_layout_mode": "custom"` to show the layout's own mobile tree on phones:

```json title="Request"
{
  "mobile_layout_mode": "custom"
}
```

The response shows `"mobile_layout_mode": "custom"`. While the mobile tree holds no blocks, phones keep showing the desktop tree, adapted as with `auto`. Add blocks to `root_block_ids.mobile` with [Append block children](/docs/api/resource/block/append-block-children), and phones show them. Switching back to `auto` or `keep_styles` keeps the mobile tree.

**General behavior**

- This is a partial update. Keys you leave out keep their value. `null` removes the icon.
- Each switch of `settings.floating_table_of_contents` is written on its own.
- The main layout can't be renamed. Sending a new `name` for it returns `400` with `operation_not_allowed` at `/name`.
- A `position` that another layout of the app has returns `400` with `duplicate_value` at `/position`.
- An uploaded icon reads as `custom`. You can send it back unchanged, but you can't set a new one.

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or an existing user API key. Automation API keys are refused.

**Path parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `record_layout_id` | `string` | Required. ID of the record layout. |

**Body parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `name` | `string` | Name of the layout, not blank. |
| `icon` | `object` \| `null` | Icon of the layout, a graphic or an emoji icon. `null` removes it. See [Icon](/docs/api/resource/icon). |
| `position` | `integer` | Position among the app's layouts, a whole number from `0`. |
| `settings` | `object` | The settings to change. See [Settings](/docs/api/resource/record-layout#settings). |
| `mobile_layout_mode` | `string` | `auto`, `keep_styles` or `custom`. |

## Next steps

- [Set the default record layout](/docs/api/resource/record-layout/set-the-default-record-layout): let records open with this layout.
- [Append block children](/docs/api/resource/block/append-block-children): fill the mobile tree.
- [Batch update blocks](/docs/api/resource/block/batch-update-blocks): change the blocks of the layout.
- [Record layout](/docs/api/resource/record-layout): the record layout object.
