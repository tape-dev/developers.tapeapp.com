---
id: retrieve-user-groups
title: Retrieve user groups
sidebar_label: Retrieve user groups
description: "List the user groups of your organization with their members."
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';
import Link from '@docusaurus/Link';

Use this endpoint to list the user groups of your organization with their members.

<EndpointBadge method="GET" url="https://api.tapeapp.com/v1/org/user-group" />

<ContextCodeBlock language="shell" title='Request'>
{`curl #BASE_URL/v1/org/user-group \\
  -H "Authorization: Bearer $TAPE_TOKEN"`}
</ContextCodeBlock>

The example shows an organization without user groups. The list is empty.

```json title="Response"
{
  "user_groups": [],
  "total": 0,
  "has_more": false,
  "next_cursor": null
}
```

## Read page by page

The example reads the first page with one group per page in an organization with two user groups. The groups are illustrative.

<ContextCodeBlock language="shell" title='Request'>
{`curl "#BASE_URL/v1/org/user-group?limit=1" \\
  -H "Authorization: Bearer $TAPE_TOKEN"`}
</ContextCodeBlock>

```json title="Response"
{
  "user_groups": [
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
  ],
  "total": 2,
  "has_more": true,
  "next_cursor": "3"
}
```

The response holds these keys:

| Key | Description |
| :-- | :-- |
| `user_groups` | [User group objects](/docs/api/resource/user-group#the-user-group-object), ordered by `user_group_id`. |
| `total` | The number of all user groups of your organization, the same on every page. |
| `has_more` | `true` if there is another page. |
| `next_cursor` | The cursor for the next page, or `null` on the last page. |

**General behavior**

- To read the next page, pass `next_cursor` as `cursor`. On the last page, `next_cursor` is `null` and `has_more` is `false`.
- `limit` counts groups, not members. Each group lists all of its members.
- A `limit` above the maximum page size is refused with `400` at `/limit`, not reduced.
- A `cursor` that isn't the `next_cursor` of a page returns `400` at `/cursor`. This also happens if the group it names was deleted. Start again without `cursor`.

**Requirements:** `organization:read`. Works with a personal access token, an OAuth access token or an existing user API key. Automation API keys are refused. Guests of the organization can't list its user groups. Their request returns `401`.

**Query parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `limit` | `integer` | How many user groups a page holds. Every page has a maximum size, which is also the default. A larger value is refused with `400`, not reduced. |
| `cursor` | `string` | The `next_cursor` of the previous page. |

## Errors

A `cursor` that isn't valid returns this:

```json title="Response"
{
  "status_code": 400,
  "endpoint": "/v1/org/user-group",
  "error_code": "dev_api_validation",
  "error_message": "The request is invalid (1 error): /cursor: The cursor is not valid for this organization's user groups; start again without a cursor.",
  "errors": [
    {
      "pointer": "/cursor",
      "code": "invalid_value",
      "message": "The cursor is not valid for this organization's user groups; start again without a cursor."
    }
  ]
}
```

## Next steps

- [User group](/docs/api/resource/user-group): the user group object.
- [Add assignments](/docs/api/resource/record-layout/add-assignments): assign a record layout to a user group.
- [User](/docs/api/resource/user): list and search the users of your organization.
- [Capabilities](/docs/api/capabilities): what `organization:read` allows.
