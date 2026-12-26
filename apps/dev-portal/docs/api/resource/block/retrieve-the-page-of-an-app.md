---
id: retrieve-the-page-of-an-app
title: Retrieve the blocks of an app
sidebar_label: Retrieve the blocks of an app
description: "Read all blocks of a dashboard or form as one nested tree."
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';
import Link from '@docusaurus/Link';

Use this endpoint to read all blocks of a dashboard or form as one nested tree. For the blocks of a database app, use [Retrieve a record layout](/docs/api/resource/block/retrieve-a-record-layout).

<EndpointBadge method="GET" url="https://api.tapeapp.com/v1/block/app/{app_id}" />

<ContextCodeBlock language="shell" title='Request'>
{`curl #BASE_URL/v1/block/app/90219 \\
  -H "Authorization: Bearer $TAPE_TOKEN"`}
</ContextCodeBlock>

```json title="Response"
{
  "root_block": {
    "object": "block",
    "block_id": "d6f9ce8f-3f94-4792-96e0-338b1c8037ca",
    "type": "dashboard",
    "app_id": 90219,
    "parent": {
      "type": "app",
      "app_id": 90219
    },
    "has_children": true,
    "version": 14,
    "created_on": "2026-12-19 17:06:31",
    "created_on_utc": "2026-12-19 16:06:31",
    "last_modified_on": "2026-12-19 17:09:07",
    "last_modified_on_utc": "2026-12-19 16:09:07",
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
    "dashboard": {
      "style": {
        "page_width": "full",
        "small_text": true,
        "floating_table_of_contents": {
          "show": true
        }
      }
    },
    "rules": [],
    "children": [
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
        "version": 6,
        "created_on": "2026-12-19 17:07:06",
        "created_on_utc": "2026-12-19 16:07:06",
        "last_modified_on": "2026-12-19 17:08:13",
        "last_modified_on_utc": "2026-12-19 16:08:13",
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
    ]
  },
  "system_blocks": []
}
```

The example is shortened. `children` shows the first block of the dashboard only.

The response is `{ root_block, system_blocks }`, the root with all its live children nested, and the system blocks. A dashboard has no system blocks. A form's submit button is in `system_blocks`:

```json title="system_blocks of a form"
[
  {
    "object": "block",
    "block_id": "058acc5a-149b-432d-abbe-06fb72be4f7c",
    "type": "submit_button",
    "app_id": 90237,
    "parent": {
      "type": "block",
      "block_id": "6fa33c75-f2e0-4b9c-b390-af03dcea818d"
    },
    "has_children": false,
    "version": 1,
    "created_on": "2026-12-19 17:09:12",
    "created_on_utc": "2026-12-19 16:09:12",
    "last_modified_on": "2026-12-19 17:09:12",
    "last_modified_on_utc": "2026-12-19 16:09:12",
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
    "submit_button": {},
    "rules": []
  }
]
```

**General behavior**

- Deleted blocks are left out.
- Leave out the read-only keys, and the blocks under `root_block.children` have the shape that [Append block children](/docs/api/resource/block/append-block-children) takes. You can build the same dashboard or form elsewhere without reshaping it. Some things can't be created through the API, so leave them out or replace them:
  - callouts and rules that hold custom code
  - uploaded images (`"type": "file"`) and uploaded icons (`"type": "custom"`), which a write accepts only unchanged
  - links to another block of the same dashboard or form, because the copied blocks get new IDs
  - reports on a private view, because a new report needs a team view
- A read may repair a form the way Tape does when it opens it, for example by adding a missing submit button.
- The whole tree costs the same as a read of one block, whatever its size. See [Limits](/docs/api/resource/block#limits).

**Requirements:** `apps:read`, and view access to the app. Works with a personal access token, an OAuth access token or an existing user API key. Automation API keys are refused.

**Path parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `app_id` | `integer` | Required. ID of the dashboard or form app. |

## Next steps

- [Append block children](/docs/api/resource/block/append-block-children): add blocks to the dashboard or form.
- [Retrieve a record layout](/docs/api/resource/block/retrieve-a-record-layout): read the blocks of a record layout.
- [App](/docs/api/resource/app): create dashboard and form apps.
