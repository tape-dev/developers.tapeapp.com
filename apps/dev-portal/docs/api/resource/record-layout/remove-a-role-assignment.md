---
id: remove-a-role-assignment
title: Remove a role assignment
sidebar_label: Remove a role assignment
description: "Remove a role from the targets of a record layout."
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';
import Link from '@docusaurus/Link';

Use this endpoint to remove a role from the targets of a record layout.

<EndpointBadge method="DELETE" url="https://api.tapeapp.com/v1/record-layout/{record_layout_id}/assignment/role/{role}" />

The example removes the role `guests`, the layout's last target.

<ContextCodeBlock language="shell" title='Request'>
{`curl -X DELETE #BASE_URL/v1/record-layout/c2af6e5e-d767-412f-b718-c592baaa5f97/assignment/role/guests \\
  -H "Authorization: Bearer $TAPE_TOKEN"`}
</ContextCodeBlock>

```json title="Response"
{
  "record_layout_id": "c2af6e5e-d767-412f-b718-c592baaa5f97",
  "targets": []
}
```

The response holds `record_layout_id` and `targets`, everyone the layout is assigned to after the change.

**General behavior**

- This endpoint takes no body.
- If the role isn't assigned to this layout, nothing changes.
- A `role` other than `guests` or `visitors` returns `404`.
- Records then open for guests, or for visitors of a shared record, with the app's default layout, unless a guest has a layout of their own.
- Guests of the organization can't change assignments. Their request returns `403`.

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or an existing user API key. Automation API keys are refused.

**Path parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `record_layout_id` | `string` | Required. ID of the record layout. |
| `role` | `string` | Required. `guests` or `visitors`. |

## Next steps

- [Retrieve assignments](/docs/api/resource/record-layout/retrieve-assignments): check who the layout is assigned to.
- [Add assignments](/docs/api/resource/record-layout/add-assignments): assign the layout to users, user groups or roles.
- [Record layout](/docs/api/resource/record-layout#assignments-and-pins): how assignments decide the layout a record opens with.
