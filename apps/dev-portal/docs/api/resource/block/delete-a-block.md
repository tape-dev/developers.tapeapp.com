---
id: delete-a-block
title: Delete a block
sidebar_label: Delete a block
description: "Delete a block with all its children."
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';
import Link from '@docusaurus/Link';

Use this endpoint to delete a block with all its children.

<EndpointBadge method="DELETE" url="https://api.tapeapp.com/v1/block/{block_id}" />

<ContextCodeBlock language="shell" title='Request'>
{`curl -X DELETE #BASE_URL/v1/block/a14324f0-d0db-4428-975b-9a6fb07f9fc3 \\
  -H "Authorization: Bearer $TAPE_TOKEN"`}
</ContextCodeBlock>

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
  "version": 4,
  "created_on": "2026-12-19 17:07:06",
  "created_on_utc": "2026-12-19 16:07:06",
  "last_modified_on": "2026-12-19 17:07:32",
  "last_modified_on_utc": "2026-12-19 16:07:32",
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
  "deleted_on": "2026-12-19 17:07:32",
  "deleted_on_utc": "2026-12-19 16:07:32",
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

The response is the deleted [block object](/docs/api/resource/block#the-block-object), with `deleted_on` set.

**General behavior**

- You can bring the block and its children back with [Restore a block](/docs/api/resource/block/restore-a-block), at the end of their parent. Keep the block ID, because no read lists deleted blocks.
- To be able to restore a block in its old place, delete it with a [batch](/docs/api/resource/block/batch-update-blocks#delete-and-restore-in-place), which returns its `position`.
- Deleting a field block never deletes its field. In the desktop tree of a database app's main record layout, a field block can only be deleted if its field no longer exists.
- Roots and system blocks can't be deleted.
- Tape doesn't clean up for you. If a delete would leave a column list with a single column, an empty column or a `tabs` block without a tab, it is refused. Delete the surrounding block instead. To keep blocks from it, move them out and delete it in the same [batch](/docs/api/resource/block/batch-update-blocks).
- A callout can be deleted, but the API can't restore it. The same goes for a block that holds one.
- This endpoint takes no body, so no `if_version`. To delete only if the block hasn't changed, use a [batch](/docs/api/resource/block/batch-update-blocks) with `if_version`.
- When you delete a column, its width goes to the other columns of the list in equal parts.

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or an existing user API key. Automation API keys are refused.

**Path parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `block_id` | `string` | Required. ID of the block to delete. |

## Next steps

- [Restore a block](/docs/api/resource/block/restore-a-block): bring a deleted block back.
- [Batch update blocks](/docs/api/resource/block/batch-update-blocks): delete only if the block didn't change, and restore it in its old place.
- [Block](/docs/api/resource/block): the block object and its rules.
