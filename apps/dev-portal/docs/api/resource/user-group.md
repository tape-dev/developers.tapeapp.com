---
id: user-group
title: User group (beta)
sidebar_label: Overview
description: "Read the user groups of your organization and their members."
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';
import Link from '@docusaurus/Link';

import { useEffect } from 'react';

export const AnchorRedirect = ({ map }) => {
  useEffect(() => { const h = window.location.hash.slice(1); if (map[h]) window.location.replace(map[h]); }, []);
  return null;
};

<AnchorRedirect map={{"retrieve-user-groups": "/docs/api/resource/user-group/retrieve-user-groups"}} />

Use this endpoint to read the user groups of your organization and their members.

A *user group* is a named set of members of your organization. Each member has at most one main group and can belong to more groups as extra groups. You need a group's `user_group_id` to [assign a record layout](/docs/api/resource/record-layout/add-assignments) to it.

:::caution Beta
The user group endpoint is in beta and open to every account. Changes stay additive under `/v1`, so new keys and values may still be added.
:::

:::info Which capability do I need?
Reading user groups needs `organization:read`. See [Capabilities](/docs/api/capabilities).
:::

The API only reads user groups. Create and change them in Tape.

- The endpoint works with a personal access token, an OAuth access token or an existing user API key, the credentials that act as a user. Automation API keys are refused with `400`.
- Guests of the organization can't read user groups. Their request returns `401`.
- A token without `organization:read` gets `403`.

## The user group object

The example group is illustrative.

```json title="User group"
{
  "user_group_id": 3,
  "name": "Sales",
  "members": [
    {
      "user_id": 21,
      "membership_type": "main"
    },
    {
      "user_id": 22,
      "membership_type": "extra"
    }
  ]
}
```

| Property | Type | Description | Example value |
| --- | --- | --- | --- |
| `user_group_id` | `number` | The user group ID. | `3` |
| `name` | `string` | The group's name. | `"Sales"` |
| `members` | `array` | Every member of the group. | |
| `members[].user_id` | `number` | The member's user ID. See [User](/docs/api/resource/user). | `21` |
| `members[].membership_type` | `string` | `main` if this is the member's main group, `extra` otherwise. A record layout assigned to the group applies only to the people whose main group it is. | `"main"` |

## Next steps

- [Retrieve user groups](/docs/api/resource/user-group/retrieve-user-groups): list the user groups of your organization.
- [Add assignments](/docs/api/resource/record-layout/add-assignments): assign a record layout to a user group.
- [User](/docs/api/resource/user): list and search the users of your organization.
- [Capabilities](/docs/api/capabilities): what `organization:read` allows.
