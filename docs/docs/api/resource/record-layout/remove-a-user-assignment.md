# Remove a user assignment

> Remove a user from the targets of a record layout.

Use this endpoint to remove a user from the targets of a record layout.

`DELETE https://api.tapeapp.com/v1/record-layout/{record_layout_id}/assignment/user/{user_id}`

The example removes the user `505702`. The layout stays assigned to the guests of the organization.

*Request*

```shell
curl -X DELETE https://api.tapeapp.com/v1/record-layout/c2af6e5e-d767-412f-b718-c592baaa5f97/assignment/user/505702 \
  -H "Authorization: Bearer $TAPE_TOKEN"
```

*Response*

```json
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

-   This endpoint takes no body.
-   If the user isn't assigned to this layout, nothing changes.
-   Records then open for the user with the layout of their main user group, or for a guest with the layout of `guests`, or else with the app's default layout.
-   Guests of the organization can't change assignments. Their request returns `403`.

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or an existing user API key. Automation API keys are refused.

**Path parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `record_layout_id` | `string` | Required. ID of the record layout. |
| `user_id` | `integer` | Required. ID of the user to remove. |

## Next steps

[

Retrieve assignments

check who the layout is assigned to.

](https://developers.tapeapp.com/docs/api/resource/record-layout/retrieve-assignments)[

Add assignments

assign the layout to users, user groups or roles.

](https://developers.tapeapp.com/docs/api/resource/record-layout/add-assignments)[

Record layout

how assignments decide the layout a record opens with.

](https://developers.tapeapp.com/docs/api/resource/record-layout#assignments-and-pins)
