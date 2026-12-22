---
id: retrieve-record-layouts
title: Retrieve record layouts
sidebar_label: Retrieve record layouts
description: "List the record layouts of a database app."
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';
import Link from '@docusaurus/Link';

Use this endpoint to list the record layouts of a database app and find the layout its records open with for you.

<EndpointBadge method="GET" url="https://api.tapeapp.com/v1/record-layout/app/{app_id}" />

The example lists the layouts of the database app `90216`. It has its main layout and the layout "Sales", which is the default.

<ContextCodeBlock language="shell" title='Request'>
{`curl #BASE_URL/v1/record-layout/app/90216 \\
  -H "Authorization: Bearer $TAPE_TOKEN"`}
</ContextCodeBlock>

```json title="Response"
{
  "record_layouts": [
    {
      "record_layout_id": "a9a6ce8e-185b-4ed5-bd02-cecd3805b0b8",
      "app_id": 90216,
      "name": null,
      "icon": null,
      "position": 0,
      "is_main": true,
      "is_default": false,
      "pinned_position": null,
      "mobile_layout_mode": "auto",
      "settings": {
        "record_width": "default",
        "page_width": "medium",
        "small_text": true,
        "comments": true,
        "activity": true,
        "templates": true,
        "references_display": "shown_after_creation",
        "floating_table_of_contents": {
          "show": false,
          "include_tabs": true,
          "include_questions": false
        }
      },
      "root_block_ids": {
        "desktop": "c6ff6a67-b1a4-447a-b31a-3133cff08130",
        "mobile": "05db276e-2bc7-4cad-bc4a-cd0879801b8e"
      }
    },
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
      "is_default": true,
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
  ],
  "total": 2,
  "effective_default_record_layout_id": "c2af6e5e-d767-412f-b718-c592baaa5f97"
}
```

The response holds these keys:

| Key | Description |
| :-- | :-- |
| `record_layouts` | The app's [record layout objects](/docs/api/resource/record-layout#the-record-layout-object), ordered by `position`. |
| `total` | The number of layouts of the app. |
| `effective_default_record_layout_id` | The layout that records of the database app open with for you. It's the layout assigned to you, to your main user group or to your role, or else the app's default layout. |

**General behavior**

- If the app doesn't have a main layout yet, reading its layouts creates one.
- The list isn't paginated. It holds every layout of the app.

**Requirements:** `apps:read`, and view access to the app. Works with a personal access token, an OAuth access token or an existing user API key. Automation API keys are refused.

**Path parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `app_id` | `integer` | Required. ID of the database app. |

## Next steps

- [Retrieve a record layout](/docs/api/resource/record-layout/retrieve-a-record-layout): read one layout.
- [Create a record layout](/docs/api/resource/record-layout/create-a-record-layout): add a layout.
- [Retrieve assignments](/docs/api/resource/record-layout/retrieve-assignments): see who a layout is assigned to.
- [Record layout](/docs/api/resource/record-layout): the record layout object.
