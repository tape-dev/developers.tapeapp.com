---
id: update-a-block
title: Update a block
sidebar_label: Update a block
description: "Change a block's content, style and rules."
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';
import Link from '@docusaurus/Link';

Use this endpoint to change a block's content, style and rules.

<EndpointBadge method="PUT" url="https://api.tapeapp.com/v1/block/{block_id}" />

The example changes the settings of a dashboard and shows its floating table of contents. These settings are on the root block.

<Tabs defaultValue="curl">

<TabItem value="curl" label="cURL">
<ContextCodeBlock language="shell" title='Request'>
{`curl -X PUT #BASE_URL/v1/block/d6f9ce8f-3f94-4792-96e0-338b1c8037ca \\
  -H "Authorization: Bearer $TAPE_TOKEN" \\
  -H "Content-Type: application/json" \\
  --data '{
    "dashboard": {
      "style": {
        "page_width": "full",
        "small_text": true,
        "floating_table_of_contents": {
          "show": true
        }
      }
    }
  }'
`}
</ContextCodeBlock>
</TabItem>

<TabItem value="json" label="JSON">

```json title="Request"
{
  "dashboard": {
    "style": {
      "page_width": "full",
      "small_text": true,
      "floating_table_of_contents": {
        "show": true
      }
    }
  }
}
```

</TabItem>
</Tabs>

```json title="Response"
{
  "object": "block",
  "block_id": "d6f9ce8f-3f94-4792-96e0-338b1c8037ca",
  "type": "dashboard",
  "app_id": 90219,
  "parent": {
    "type": "app",
    "app_id": 90219
  },
  "has_children": true,
  "version": 4,
  "created_on": "2026-12-19 17:06:31",
  "created_on_utc": "2026-12-19 16:06:31",
  "last_modified_on": "2026-12-19 17:07:26",
  "last_modified_on_utc": "2026-12-19 16:07:26",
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
  "rules": []
}
```

The response is the updated [block object](/docs/api/resource/block#the-block-object).

## Use cases

### Relabel a form's submit button

Update the block named by `form.submit_button_block_id` of the form's root:

```json title="Request"
{
  "submit_button": {
    "label": "Send request",
    "color": "blue"
  }
}
```

### Change how a field block looks

Send the style under the `field` key. A style key is accepted only for field types that have it. See [Style keys of a field block](/docs/api/resource/block#style-keys-of-a-field-block).

```json title="Request"
{
  "field": {
    "style": {
      "label_wrap": true,
      "input_style": "outlined"
    }
  }
}
```

The placeholder and the tooltip are style keys of the field block too. See [Placeholder and tooltip](/docs/api/resource/block#placeholder-and-tooltip).

### Turn a toggle list into a toggle heading

Set `style.heading` on the toggle. `null` makes it a toggle list again.

```json title="Request"
{
  "toggle": {
    "style": {
      "heading": "heading_3"
    }
  }
}
```

**General behavior**

- This is a partial update. Inside the payload, an omitted key keeps its value and `null` clears it. Some keys can't be cleared and refuse `null`, for example `rich_text`, a section's `title`, a field block's `field_id`, `report_type` and a column's `width_ratio`. To empty a text, send `[]`. Nested objects such as `style` are merged key by key. Lists, icons and rich text are replaced as a whole.
- `type` is optional. If you send it, it must equal the block's type, because a block never changes its type.
- `rules`, when sent, replaces the block's rules. Rules that hold custom code stay.
- A field block can't create a field on update. Use `field_id`.
- With `if_version`, the update is refused with `409` if the block changed since you read it. See [Versions](/docs/api/resource/block#versions).

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or an existing user API key. Automation API keys are refused.

**Path parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `block_id` | `string` | Required. ID of the block to update. |

**Body parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `type` | `string` | The block's type. Optional. |
| `<type>` | `object` | The payload changes, under the block's type key. |
| `rules` | `Array` | The new show and hide rules. See [Rules](/docs/api/resource/block#rules). |
| `if_version` | `integer` | Update only if the block's `version` is still this one. See [Versions](/docs/api/resource/block#versions). |

## Next steps

- [Batch update blocks](/docs/api/resource/block/batch-update-blocks): change several blocks as one change.
- [Move a block](/docs/api/resource/block/move-a-block): put a block somewhere else.
- [Versions](/docs/api/resource/block#versions): avoid overwriting someone else's change.
