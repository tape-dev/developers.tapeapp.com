---
id: remove-a-user-group-assignment
title: Remove a user group assignment
sidebar_label: Remove a user group assignment
description: "Remove a user group from the targets of a record layout."
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';
import Link from '@docusaurus/Link';

Use this endpoint to remove a user group from the targets of a record layout.

<EndpointBadge method="DELETE" url="https://api.tapeapp.com/v1/record-layout/{record_layout_id}/assignment/user-group/{user_group_id}" />

The example removes the user group `3`, an illustrative ID. The group wasn't assigned to the layout, so nothing changes, and the layout stays assigned to the guests of the organization.

<ContextCodeBlock language="shell" title='Request'>
{`curl -X DELETE #BASE_URL/v1/record-layout/c2af6e5e-d767-412f-b718-c592baaa5f97/assignment/user-group/3 \\
  -H "Authorization: Bearer $TAPE_TOKEN"`}
</ContextCodeBlock>

```json title="Response"
{
  "record_layout_id": "c2af6e5e-d767-412f-b718-c592baaa5f97",
  "targets": [
    {
      "type": "role",
      "role": "guests"
    }
  ]
}
```

The response holds `record_layout_id` and `targets`, everyone the layout is assigned to after the change.

**General behavior**

- This endpoint takes no body.
- If the user group isn't assigned to this layout, nothing changes and the request still returns `200`.
- The assignment applied only to the people whose main group it is. Records then open for them with the layout assigned to them, or else with the app's default layout.
- Guests of the organization can't change assignments. Their request returns `403`.

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or an existing user API key. Automation API keys are refused.

**Path parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `record_layout_id` | `string` | Required. ID of the record layout. |
| `user_group_id` | `integer` | Required. ID of the user group to remove. |

## Next steps

- [Retrieve assignments](/docs/api/resource/record-layout/retrieve-assignments): check who the layout is assigned to.
- [Retrieve user groups](/docs/api/resource/user-group/retrieve-user-groups): list the user groups of your organization.
- [Add assignments](/docs/api/resource/record-layout/add-assignments): assign the layout to users, user groups or roles.
- [Record layout](/docs/api/resource/record-layout#assignments-and-pins): how assignments decide the layout a record opens with.
