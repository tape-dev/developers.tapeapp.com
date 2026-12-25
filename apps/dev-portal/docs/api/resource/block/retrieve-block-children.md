---
id: retrieve-block-children
title: Retrieve block children
sidebar_label: Retrieve block children
description: "Read the direct children of a block, one page at a time."
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';
import Link from '@docusaurus/Link';

Use this endpoint to read the direct children of a block, one page at a time.

<EndpointBadge method="GET" url="https://api.tapeapp.com/v1/block/{block_id}/children" />

<ContextCodeBlock language="shell" title='Request'>
{`curl "#BASE_URL/v1/block/d6f9ce8f-3f94-4792-96e0-338b1c8037ca/children?limit=2" \\
  -H "Authorization: Bearer $TAPE_TOKEN"`}
</ContextCodeBlock>

```json title="Response"
{
  "blocks": [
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
  ],
  "has_more": true,
  "next_cursor": "9274bea3-2941-4b8b-bcc8-83d0dacfcc77"
}
```

The example is shortened. `blocks` shows the first of the two children only.

The response is `{ blocks, has_more, next_cursor }`. `blocks` lists the children in order, without their own children. To read the next page, pass `next_cursor` as `cursor`. `has_more` is `false` on the last page, where `next_cursor` is `null`.

**General behavior**

- Deleted blocks are left out.
- A block that holds no children returns an empty `blocks` list.

**Requirements:** `apps:read`, and view access to the app. Works with a personal access token, an OAuth access token or an existing user API key. Automation API keys are refused.

**Path parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `block_id` | `string` | Required. ID of the block whose children you read. |

**Query parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `limit` | `integer` | How many children to return per page. Every page has a maximum size, which is also the default. A larger value is refused with `400`, not reduced. |
| `cursor` | `string` | The `next_cursor` of the previous page. If the block it points to was deleted or moved away in the meantime, the request returns `400`. Start again without `cursor`. |

## Next steps

- [Append block children](/docs/api/resource/block/append-block-children): add blocks below a block.
- [Retrieve a block](/docs/api/resource/block/retrieve-a-block): read one block.
- [Retrieve the blocks of an app](/docs/api/resource/block/retrieve-the-page-of-an-app): read a whole dashboard or form at once.
