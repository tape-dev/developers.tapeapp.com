# Unpin a record layout

> Stop offering a pinned layout when a record of its app opens.

Use this endpoint to unpin a record layout, so members are no longer offered it in the layout switcher.

`DELETE https://api.tapeapp.com/v1/record-layout/{record_layout_id}/pin`

*Request*

```shell
curl -X DELETE https://api.tapeapp.com/v1/record-layout/c2af6e5e-d767-412f-b718-c592baaa5f97/pin \
  -H "Authorization: Bearer $TAPE_TOKEN"
```

*Response*

```json
{
  "record_layout": {
    "record_layout_id": "c2af6e5e-d767-412f-b718-c592baaa5f97",
    "app_id": 90216,
    "name": "Sales",
    "icon": {
      "type": "graphic",
      "id": "star",
      "color": "blue"
    },
    "position": 1,
    "is_main": false,
    "is_default": true,
    "pinned_position": null,
    "mobile_layout_mode": "custom",
    "settings": {
      "record_width": "wide",
      "page_width": "full",
      "small_text": false,
      "comments": true,
      "activity": true,
      "templates": true,
      "references_display": "always_shown",
      "floating_table_of_contents": {
        "show": true,
        "include_tabs": true,
        "include_questions": false
      }
    },
    "root_block_ids": {
      "desktop": "9732fc3d-c39f-41e1-a50f-01ecf075030f",
      "mobile": "341132b6-aa6c-454b-8af0-872a3ac37d2f"
    }
  }
}
```

The response is `record_layout`, the [record layout object](https://developers.tapeapp.com/docs/api/resource/record-layout#the-record-layout-object) after the change. Its `pinned_position` is `null`.

**General behavior**

-   This endpoint takes no body and returns `200`.
-   Unpinning a layout that isn't pinned changes nothing.
-   Unpinning doesn't change the layout's assignments or whether it's the default.

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or an existing user API key. Automation API keys are refused.

**Path parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `record_layout_id` | `string` | Required. ID of the record layout to unpin. |

## Next steps

[

Pin a record layout

offer a layout again.

](https://developers.tapeapp.com/docs/api/resource/record-layout/pin-a-record-layout)[

Retrieve record layouts

check which layouts are pinned.

](https://developers.tapeapp.com/docs/api/resource/record-layout/retrieve-record-layouts)[

Record layout

how pins and assignments work.

](https://developers.tapeapp.com/docs/api/resource/record-layout#assignments-and-pins)
