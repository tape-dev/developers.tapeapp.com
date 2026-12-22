# Retrieve a record layout

> Read one record layout.

Use this endpoint to read one record layout.

`GET https://api.tapeapp.com/v1/record-layout/{record_layout_id}`

*Request*

```shell
curl https://api.tapeapp.com/v1/record-layout/c2af6e5e-d767-412f-b718-c592baaa5f97 \
  -H "Authorization: Bearer $TAPE_TOKEN"
```

*Response*

```json
{
  "record_layout_id": "c2af6e5e-d767-412f-b718-c592baaa5f97",
  "app_id": 90216,
  "name": "Sales view",
  "icon": {
    "type": "graphic",
    "id": "star",
    "color": "blue"
  },
  "position": 1,
  "is_main": false,
  "is_default": false,
  "pinned_position": null,
  "mobile_layout_mode": "auto",
  "settings": {
    "record_width": "wide",
    "page_width": "full",
    "small_text": false,
    "comments": true,
    "activity": true,
    "templates": true,
    "references_display": "always_shown",
    "floating_table_of_contents": {
      "show": false,
      "include_tabs": true,
      "include_questions": false
    }
  },
  "root_block_ids": {
    "desktop": "9732fc3d-c39f-41e1-a50f-01ecf075030f",
    "mobile": "341132b6-aa6c-454b-8af0-872a3ac37d2f"
  }
}
```

The response is the [record layout object](https://developers.tapeapp.com/docs/api/resource/record-layout#the-record-layout-object). To read its blocks, use [Retrieve a record layout](https://developers.tapeapp.com/docs/api/resource/block/retrieve-a-record-layout) on the Block resource.

**General behavior**

-   A layout you can't see, or one that was deleted, returns `404`.

**Requirements:** `apps:read`, and view access to the app. Works with a personal access token, an OAuth access token or an existing user API key. Automation API keys are refused.

**Path parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `record_layout_id` | `string` | Required. ID of the record layout. |

## Next steps

[

Retrieve record layouts

list every layout of an app.

](https://developers.tapeapp.com/docs/api/resource/record-layout/retrieve-record-layouts)[

Update a record layout

change the layout.

](https://developers.tapeapp.com/docs/api/resource/record-layout/update-a-record-layout)[

Blocks of a record layout

read its blocks.

](https://developers.tapeapp.com/docs/api/resource/block/retrieve-a-record-layout)[

Record layout

the record layout object.

](https://developers.tapeapp.com/docs/api/resource/record-layout)
