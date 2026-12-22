# Retrieve assignments

> List the users, user groups and roles a record layout is assigned to.

Use this endpoint to list the users, user groups and roles a record layout is assigned to.

`GET https://api.tapeapp.com/v1/record-layout/{record_layout_id}/assignment`

The example reads a layout that is assigned to the user `505702` and to the guests of the organization.

*Request*

```shell
curl https://api.tapeapp.com/v1/record-layout/c2af6e5e-d767-412f-b718-c592baaa5f97/assignment \
  -H "Authorization: Bearer $TAPE_TOKEN"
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
    }
  ]
}
```

The response holds `record_layout_id` and `targets`. Each target is a user (`user_id`), a user group (`user_group_id`) or a role (`guests` or `visitors`). See [Assignments and pins](https://developers.tapeapp.com/docs/api/resource/record-layout#assignments-and-pins).

**General behavior**

-   For a `user_group` target, the layout applies only to the people whose main group it is. Extra groups don't count.
-   `targets` is `[]` if the layout isn't assigned to anyone.
-   A guest of the organization only sees the targets that concern them.

**Requirements:** `apps:read`, and view access to the app. Works with a personal access token, an OAuth access token or an existing user API key. Automation API keys are refused.

**Path parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `record_layout_id` | `string` | Required. ID of the record layout. |

## Next steps

[

Add assignments

assign the layout to more users, user groups or roles.

](https://developers.tapeapp.com/docs/api/resource/record-layout/add-assignments)[

Remove a user assignment

take a user off the layout.

](https://developers.tapeapp.com/docs/api/resource/record-layout/remove-a-user-assignment)[

Retrieve user groups

find the members of a user group.

](https://developers.tapeapp.com/docs/api/resource/user-group/retrieve-user-groups)[

Record layout

how assignments decide the layout a record opens with.

](https://developers.tapeapp.com/docs/api/resource/record-layout#assignments-and-pins)
