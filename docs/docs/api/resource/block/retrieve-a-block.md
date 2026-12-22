# Retrieve a block

> Read one block, without its children.

Use this endpoint to read one block, without its children.

`GET https://api.tapeapp.com/v1/block/{block_id}`

*Request*

```shell
curl https://api.tapeapp.com/v1/block/a14324f0-d0db-4428-975b-9a6fb07f9fc3 \
  -H "Authorization: Bearer $TAPE_TOKEN"
```

*Response*

```json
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

The response is the [block object](https://developers.tapeapp.com/docs/api/resource/block#the-block-object).

**General behavior**

-   You can still read a deleted block. Its `deleted_on` is set.
-   A block that doesn't exist, or that you can't see, returns `404`.

**Requirements:** `apps:read`, and view access to the app. Works with a personal access token, an OAuth access token or an existing user API key. Automation API keys are refused.

**Path parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `block_id` | `string` | Required. ID of the block. |

## Next steps

[

Update a block

change the block you read.

](https://developers.tapeapp.com/docs/api/resource/block/update-a-block)[

Retrieve block children

read the blocks below it.

](https://developers.tapeapp.com/docs/api/resource/block/retrieve-block-children)[

Block

the block object and its rules.

](https://developers.tapeapp.com/docs/api/resource/block)
