---
id: move-a-block
title: Move a block
sidebar_label: Move a block
description: "Move a block, with its children, to another place in the same dashboard, form or record layout tree."
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';
import Link from '@docusaurus/Link';

Use this endpoint to move a block, with its children, to another place in the same dashboard, form or record layout tree.

<EndpointBadge method="POST" url="https://api.tapeapp.com/v1/block/{block_id}/move" />

The example moves the text block to the top of the dashboard.

<Tabs defaultValue="curl">

<TabItem value="curl" label="cURL">
<ContextCodeBlock language="shell" title='Request'>
{`curl -X POST #BASE_URL/v1/block/a14324f0-d0db-4428-975b-9a6fb07f9fc3/move \\
  -H "Authorization: Bearer $TAPE_TOKEN" \\
  -H "Content-Type: application/json" \\
  --data '{
    "parent_block_id": "d6f9ce8f-3f94-4792-96e0-338b1c8037ca",
    "position": {
      "type": "start"
    }
  }'
`}
</ContextCodeBlock>
</TabItem>

<TabItem value="json" label="JSON">

```json title="Request"
{
  "parent_block_id": "d6f9ce8f-3f94-4792-96e0-338b1c8037ca",
  "position": {
    "type": "start"
  }
}
```

</TabItem>
</Tabs>

```json title="Response"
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
  "version": 3,
  "created_on": "2026-12-19 17:07:06",
  "created_on_utc": "2026-12-19 16:07:06",
  "last_modified_on": "2026-12-19 17:07:27",
  "last_modified_on_utc": "2026-12-19 16:07:27",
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

The response is the moved [block object](/docs/api/resource/block#the-block-object).

**General behavior**

- Blocks move within the same tree only. A block never moves to another app, to another record layout or between a layout's desktop and mobile tree.
- To reorder a block, send its current parent as `parent_block_id`.
- Roots and system blocks can't be moved. A callout can't be moved either, except inside a block that holds it.
- A column that joins or leaves a column list changes the widths of the other columns. See [Column widths](/docs/api/resource/block#block-types).
- A section never moves into another section, and a group never into another group, at any depth. Such a move is refused with `placement_not_allowed`.
- A move is also refused if it would leave a column without a block, a column list with a single column, or a `tabs` block without a tab.
- With `if_version`, the move is refused with `409` if the block changed since you read it. See [Versions](/docs/api/resource/block#versions).

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or an existing user API key. Automation API keys are refused.

**Path parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `block_id` | `string` | Required. ID of the block to move. |

**Body parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `parent_block_id` | `string` | Required. The new parent, a block of the same tree. |
| `position` | `object` | Where the block goes among the new parent's children (default `end`). Same format as in [Append block children](/docs/api/resource/block/append-block-children). |
| `if_version` | `integer` | Move only if the block's `version` is still this one. See [Versions](/docs/api/resource/block#versions). |

## Next steps

- [Batch update blocks](/docs/api/resource/block/batch-update-blocks): move several blocks as one change.
- [Where blocks may sit](/docs/api/resource/block#where-blocks-may-sit): which parent takes which block.
- [Retrieve block children](/docs/api/resource/block/retrieve-block-children): check the new order.
