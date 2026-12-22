---
id: delete-a-record-layout
title: Delete a record layout
sidebar_label: Delete a record layout
description: "Delete a record layout of a database app."
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';
import Link from '@docusaurus/Link';

Use this endpoint to delete a record layout of a database app.

<EndpointBadge method="DELETE" url="https://api.tapeapp.com/v1/record-layout/{record_layout_id}" />

<ContextCodeBlock language="shell" title='Request'>
{`curl -X DELETE #BASE_URL/v1/record-layout/c2af6e5e-d767-412f-b718-c592baaa5f97 \\
  -H "Authorization: Bearer $TAPE_TOKEN"`}
</ContextCodeBlock>

```json title="Response"
{
  "record_layout_id": "c2af6e5e-d767-412f-b718-c592baaa5f97"
}
```

The response holds the ID of the deleted layout. Reading it afterwards returns `404`.

**General behavior**

- The main layout can't be deleted. Trying returns `400` with `operation_not_allowed` at `/record_layout_id`.
- If the layout was the app's default, the main layout becomes the default in the same write.
- The layout's user, user group and role assignments are removed in the same write. Records then open for those people with their next layout. See [Assignments and pins](/docs/api/resource/record-layout#assignments-and-pins).
- Record templates that named the layout fall back to the app's default layout.
- The API can't restore a deleted layout, and `reject_access_widening` doesn't cover this endpoint.

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or an existing user API key. Automation API keys are refused.

**Path parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `record_layout_id` | `string` | Required. ID of the record layout to delete. |

## Next steps

- [Retrieve record layouts](/docs/api/resource/record-layout/retrieve-record-layouts): check which layouts remain.
- [Set the default record layout](/docs/api/resource/record-layout/set-the-default-record-layout): choose the layout records open with.
- [Record layout](/docs/api/resource/record-layout): the record layout object.
