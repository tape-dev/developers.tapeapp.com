# Set the default record layout

> Make a layout the one that records of its app open with.

Use this endpoint to make a layout the one that records of its app open with.

`POST https://api.tapeapp.com/v1/record-layout/{record_layout_id}/default`

*Request*

```shell
curl -X POST https://api.tapeapp.com/v1/record-layout/c2af6e5e-d767-412f-b718-c592baaa5f97/default \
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

The response is `record_layout`, the [record layout object](https://developers.tapeapp.com/docs/api/resource/record-layout#the-record-layout-object) after the change. Its `is_default` is `true`.

**General behavior**

-   This endpoint takes no body and returns `200`.
-   The app's previous default layout gets `is_default: false` in the same write.
-   Records open with the default layout for everyone without an assigned layout. A layout assigned to a user, to their main user group or to `guests` wins over it. See [Assignments and pins](https://developers.tapeapp.com/docs/api/resource/record-layout#assignments-and-pins).

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or an existing user API key. Automation API keys are refused.

**Path parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `record_layout_id` | `string` | Required. ID of the record layout to make the default. |

## Next steps

[

Retrieve record layouts

check which layout is the default.

](https://developers.tapeapp.com/docs/api/resource/record-layout/retrieve-record-layouts)[

Add assignments

give some people another layout.

](https://developers.tapeapp.com/docs/api/resource/record-layout/add-assignments)[

Update a record layout

change a layout's name, settings or position.

](https://developers.tapeapp.com/docs/api/resource/record-layout/update-a-record-layout)[

Record layout

the record layout object.

](https://developers.tapeapp.com/docs/api/resource/record-layout)
