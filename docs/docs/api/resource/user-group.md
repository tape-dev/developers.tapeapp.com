# User group (beta)

> Read the user groups of your organization and their members.

Use this endpoint to read the user groups of your organization and their members.

A *user group* is a named set of members of your organization. Each member has at most one main group and can belong to more groups as extra groups. You need a group's `user_group_id` to [assign a record layout](https://developers.tapeapp.com/docs/api/resource/record-layout/add-assignments) to it.

> Beta
> 
> The user group endpoint is in beta and open to every account. Changes stay additive under `/v1`, so new keys and values may still be added.

> Which capability do I need?
> 
> Reading user groups needs `organization:read`. See [Capabilities](https://developers.tapeapp.com/docs/api/capabilities).

The API only reads user groups. Create and change them in Tape.

-   The endpoint works with a personal access token, an OAuth access token or an existing user API key, the credentials that act as a user. Automation API keys are refused with `400`.
-   Guests of the organization can't read user groups. Their request returns `401`.
-   A token without `organization:read` gets `403`.

## The user group object

The example group is illustrative.

*User group*

```json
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
| `members` | `array` | Every member of the group. |  |
| `members[].user_id` | `number` | The member's user ID. See [User](https://developers.tapeapp.com/docs/api/resource/user). | `21` |
| `members[].membership_type` | `string` | `main` if this is the member's main group, `extra` otherwise. A record layout assigned to the group applies only to the people whose main group it is. | `"main"` |

## Next steps

[

Retrieve user groups

list the user groups of your organization.

](https://developers.tapeapp.com/docs/api/resource/user-group/retrieve-user-groups)[

Add assignments

assign a record layout to a user group.

](https://developers.tapeapp.com/docs/api/resource/record-layout/add-assignments)[

User

list and search the users of your organization.

](https://developers.tapeapp.com/docs/api/resource/user)[

Capabilities

what `organization:read` allows.

](https://developers.tapeapp.com/docs/api/capabilities)
