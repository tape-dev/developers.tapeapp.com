# Add assignments

> Assign a record layout to users, user groups or roles.

Use this endpoint to assign a record layout to users, user groups or roles. Records of its database app then open with this layout for them.

`POST https://api.tapeapp.com/v1/record-layout/{record_layout_id}/assignment`

The example assigns the layout to the user `505702`, to the guests of the organization and to the visitors of shared records.

**cURL**

*Request*

```shell
curl -X POST https://api.tapeapp.com/v1/record-layout/c2af6e5e-d767-412f-b718-c592baaa5f97/assignment \
  -H "Authorization: Bearer $TAPE_TOKEN" \
  -H "Content-Type: application/json" \
  --data '{
    "targets": [
      { "type": "user", "user_id": 505702 },
      { "type": "role", "role": "guests" },
      { "type": "role", "role": "visitors" }
    ]
  }'
```

**JSON**

*Request*

```json
{
  "targets": [
    {
      "type": "user",
      "user_id": 505702
    },
    {
      "type": "role",
      "role": "guests"
    },
    {
      "type": "role",
      "role": "visitors"
    }
  ]
}
```

*Response*

```json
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
    },
    {
      "type": "role",
      "role": "visitors"
    }
  ]
}
```

The response holds `record_layout_id` and `targets`, everyone the layout is assigned to after the change. The request returns `200`.

## Assign a user group

A user group target names the group's `user_group_id`. Find it with [Retrieve user groups](https://developers.tapeapp.com/docs/api/resource/user-group/retrieve-user-groups). The group ID `3` below is illustrative:

*Request*

```json
{
  "targets": [
    {
      "type": "user_group",
      "user_group_id": 3
    }
  ]
}
```

**General behavior**

-   A layout assigned to a user group applies only to the people whose **main group** it is. People who have the group as an extra group, and guests, don't get it. To see who that is, read the group's `membership_type` with [Retrieve user groups](https://developers.tapeapp.com/docs/api/resource/user-group/retrieve-user-groups).
-   Send at least one target, each one once. A request with too many targets returns `400`.
-   A target that is assigned to another layout of the app moves to this one.
-   A target that is already assigned to this layout stays as it is.
-   A user or user group that isn't in your organization returns `400` with `not_found` at `/targets`. So does a deleted user group.
-   Guests of the organization can't assign layouts. Their request returns `403`.

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or an existing user API key. Automation API keys are refused.

**Path parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `record_layout_id` | `string` | Required. ID of the record layout to assign. |

**Body parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `targets` | `array` | Required. The targets to assign the layout to. |
| `targets[].type` | `string` | Required. `user`, `user_group` or `role`. |
| `targets[].user_id` | `integer` | Required for `user`. ID of a user of your organization. |
| `targets[].user_group_id` | `integer` | Required for `user_group`. ID of a user group of your organization. |
| `targets[].role` | `string` | Required for `role`. `guests` for guests of the organization, `visitors` for visitors of a shared record. |

## Next steps

[

Retrieve assignments

check who the layout is assigned to.

](https://developers.tapeapp.com/docs/api/resource/record-layout/retrieve-assignments)[

Retrieve user groups

find the `user_group_id` of a group.

](https://developers.tapeapp.com/docs/api/resource/user-group/retrieve-user-groups)[

Remove a user assignment

take a user off the layout.

](https://developers.tapeapp.com/docs/api/resource/record-layout/remove-a-user-assignment)[

Pin a record layout

offer the layout to every member and guest instead.

](https://developers.tapeapp.com/docs/api/resource/record-layout/pin-a-record-layout)
