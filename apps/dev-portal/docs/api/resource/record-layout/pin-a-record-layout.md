---
id: pin-a-record-layout
title: Pin a record layout
sidebar_label: Pin a record layout
description: "Offer a layout to every member and guest when a record of its app opens."
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';
import Link from '@docusaurus/Link';

Use this endpoint to pin a record layout. Every member and every guest of the organization is offered a pinned layout in the layout switcher of a record of its app.

<EndpointBadge method="POST" url="https://api.tapeapp.com/v1/record-layout/{record_layout_id}/pin" />

<ContextCodeBlock language="shell" title='Request'>
{`curl -X POST #BASE_URL/v1/record-layout/c2af6e5e-d767-412f-b718-c592baaa5f97/pin \\
  -H "Authorization: Bearer $TAPE_TOKEN"`}
</ContextCodeBlock>

```json title="Response"
{
  "record_layout": {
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
    "is_default": true,
    "pinned_position": 1,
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
}
```

The response is `record_layout`, the [record layout object](/docs/api/resource/record-layout#the-record-layout-object) after the change. Its `pinned_position` is a number.

**General behavior**

- This endpoint takes no body and returns `200`.
- The layout goes after the app's other pinned layouts.
- Pinning a layout that is already pinned changes nothing. It keeps its `pinned_position`.
- Pinning doesn't change the layout's assignments or whether it's the default.

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or an existing user API key. Automation API keys are refused.

**Path parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `record_layout_id` | `string` | Required. ID of the record layout to pin. |

## Next steps

- [Unpin a record layout](/docs/api/resource/record-layout/unpin-a-record-layout): stop offering a layout.
- [Retrieve record layouts](/docs/api/resource/record-layout/retrieve-record-layouts): check which layouts are pinned.
- [Add assignments](/docs/api/resource/record-layout/add-assignments): choose who opens records with a layout.
- [Record layout](/docs/api/resource/record-layout#assignments-and-pins): how pins and assignments work.
