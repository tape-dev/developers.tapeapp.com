---
id: retrieve-assignments
title: Retrieve assignments
sidebar_label: Retrieve assignments
description: "List the users, user groups and roles a record layout is assigned to."
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';
import Link from '@docusaurus/Link';

Use this endpoint to list the users, user groups and roles a record layout is assigned to.

<EndpointBadge method="GET" url="https://api.tapeapp.com/v1/record-layout/{record_layout_id}/assignment" />

The example reads a layout that is assigned to the user `505702` and to the guests of the organization.

<ContextCodeBlock language="shell" title='Request'>
{`curl #BASE_URL/v1/record-layout/c2af6e5e-d767-412f-b718-c592baaa5f97/assignment \\
  -H "Authorization: Bearer $TAPE_TOKEN"`}
</ContextCodeBlock>

```json title="Response"
{
  "record_layout_id": "c2af6e5e-d767-412f-b718-c592baaa5f97",
  "targets": [
    {
      "type": "user",
      "user_id": 505702
    },
    {
      "type": "role",
      "role": "guests"
    }
  ]
}
```

The response holds `record_layout_id` and `targets`. Each target is a user (`user_id`), a user group (`user_group_id`) or a role (`guests` or `visitors`). See [Assignments and pins](/docs/api/resource/record-layout#assignments-and-pins).

**General behavior**

- For a `user_group` target, the layout applies only to the people whose main group it is. Extra groups don't count.
- `targets` is `[]` if the layout isn't assigned to anyone.
- A guest of the organization only sees the targets that concern them.

**Requirements:** `apps:read`, and view access to the app. Works with a personal access token, an OAuth access token or an existing user API key. Automation API keys are refused.

**Path parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `record_layout_id` | `string` | Required. ID of the record layout. |

## Next steps

- [Add assignments](/docs/api/resource/record-layout/add-assignments): assign the layout to more users, user groups or roles.
- [Remove a user assignment](/docs/api/resource/record-layout/remove-a-user-assignment): take a user off the layout.
- [Retrieve user groups](/docs/api/resource/user-group/retrieve-user-groups): find the members of a user group.
- [Record layout](/docs/api/resource/record-layout#assignments-and-pins): how assignments decide the layout a record opens with.
