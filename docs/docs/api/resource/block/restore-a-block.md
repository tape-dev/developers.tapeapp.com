# Restore a block

> Bring back a deleted block with its children.

Use this endpoint to bring back a deleted block with its children.

`POST https://api.tapeapp.com/v1/block/{block_id}/restore`

The example restores the text block that was the first block of the dashboard before it was deleted.

*Request*

```shell
curl -X POST https://api.tapeapp.com/v1/block/a14324f0-d0db-4428-975b-9a6fb07f9fc3/restore \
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
  "version": 5,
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

The response is the restored [block object](https://developers.tapeapp.com/docs/api/resource/block#the-block-object).

**General behavior**

-   The block goes back to the **end** of its parent. Its old position isn't kept. In the example, the text block was the first block of the dashboard and comes back as the last one.
-   To put a block back where it was, delete and restore it with the commands of a [batch](https://developers.tapeapp.com/docs/api/resource/block/batch-update-blocks#delete-and-restore-in-place). A batch's `delete` returns the block's `position`, which a batch's `restore` takes.
-   Children that were deleted on their own before the block stay deleted. Restore them after it.
-   A restore is refused while the parent is deleted, or when the restored blocks would break a rule, for example a second block for one field.
-   Column widths aren't restored. When a column comes back, all columns of its list get an equal share.
-   Every block that comes back is checked as if it were set anew. A report among them that ignores record permissions needs the rights to set that.
-   A callout can't be restored, and neither can a block that holds one. Only the Tape app creates callouts.
-   Restoring a block that isn't deleted changes nothing, so a retry is safe.

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or an existing user API key. Automation API keys are refused.

**Path parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `block_id` | `string` | Required. ID of the deleted block. |

## Next steps

[

Delete a block

the delete a restore undoes.

](https://developers.tapeapp.com/docs/api/resource/block/delete-a-block)[

Batch update blocks

restore a block in its old place.

](https://developers.tapeapp.com/docs/api/resource/block/batch-update-blocks)[

Retrieve a block

read the restored block.

](https://developers.tapeapp.com/docs/api/resource/block/retrieve-a-block)
