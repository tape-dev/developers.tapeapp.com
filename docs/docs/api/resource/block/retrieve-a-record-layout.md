# Retrieve a record layout

> Read one tree of a record layout as a nested tree.

Use this endpoint to read one tree of a [record layout](https://developers.tapeapp.com/docs/api/resource/record-layout) as a nested tree.

`GET https://api.tapeapp.com/v1/block/record-layout/{record_layout_id}`

*Request*

```shell
curl "https://api.tapeapp.com/v1/block/record-layout/3f2daccd-000a-45e4-ad5b-e21068f40801?platform=desktop" \
  -H "Authorization: Bearer $TAPE_TOKEN"
```

*Response*

```json
{
  "root_block": {
    "object": "block",
    "block_id": "bde36790-4f3a-474d-b2e4-05d3f25e9c35",
    "type": "record_layout",
    "app_id": 90217,
    "record_layout_id": "3f2daccd-000a-45e4-ad5b-e21068f40801",
    "platform": "desktop",
    "parent": {
      "type": "record_layout",
      "record_layout_id": "3f2daccd-000a-45e4-ad5b-e21068f40801"
    },
    "has_children": true,
    "version": 4,
    "created_on": "2026-12-19 17:06:23",
    "created_on_utc": "2026-12-19 16:06:23",
    "last_modified_on": "2026-12-19 17:10:07",
    "last_modified_on_utc": "2026-12-19 16:10:07",
    "created_by": null,
    "last_modified_by": {
      "type": "user",
      "user_id": 503867,
      "name": "Juliet Adams"
    },
    "deleted_on": null,
    "deleted_on_utc": null,
    "record_layout": {
      "references_block_id": "fcee92b6-25d2-478e-99a0-11ef0ffc4c43",
      "comments": true,
      "activity": true,
      "references_display": "shown_after_creation",
      "style": {
        "page_width": "medium",
        "default_column_gap": "medium"
      }
    },
    "rules": [],
    "children": [
      {
        "object": "block",
        "block_id": "a372f0c9-938a-47cb-9ebf-46bbeb0d4449",
        "type": "heading_2",
        "app_id": 90217,
        "record_layout_id": "3f2daccd-000a-45e4-ad5b-e21068f40801",
        "platform": "desktop",
        "parent": {
          "type": "block",
          "block_id": "bde36790-4f3a-474d-b2e4-05d3f25e9c35"
        },
        "has_children": false,
        "version": 2,
        "created_on": "2026-12-19 17:10:07",
        "created_on_utc": "2026-12-19 16:10:07",
        "last_modified_on": "2026-12-19 17:10:07",
        "last_modified_on_utc": "2026-12-19 16:10:07",
        "created_by": {
          "type": "user",
          "user_id": 503867,
          "name": "Juliet Adams"
        },
        "last_modified_by": {
          "type": "user",
          "user_id": 503867,
          "name": "Juliet Adams"
        },
        "deleted_on": null,
        "deleted_on_utc": null,
        "heading_2": {
          "rich_text": [
            {
              "type": "text",
              "text": {
                "content": "Deal",
                "link": null
              },
              "annotations": {
                "bold": false,
                "italic": false,
                "strikethrough": false,
                "underline": false,
                "code": false,
                "color": "default"
              },
              "plain_text": "Deal"
            }
          ]
        },
        "rules": []
      },
      {
        "object": "block",
        "block_id": "03830eb6-baa0-4165-8295-9fb1248dab34",
        "type": "details_panel",
        "app_id": 90217,
        "record_layout_id": "3f2daccd-000a-45e4-ad5b-e21068f40801",
        "platform": "desktop",
        "parent": {
          "type": "block",
          "block_id": "bde36790-4f3a-474d-b2e4-05d3f25e9c35"
        },
        "has_children": true,
        "version": 2,
        "created_on": "2026-12-19 17:10:07",
        "created_on_utc": "2026-12-19 16:10:07",
        "last_modified_on": "2026-12-19 17:10:07",
        "last_modified_on_utc": "2026-12-19 16:10:07",
        "created_by": {
          "type": "user",
          "user_id": 503867,
          "name": "Juliet Adams"
        },
        "last_modified_by": {
          "type": "user",
          "user_id": 503867,
          "name": "Juliet Adams"
        },
        "deleted_on": null,
        "deleted_on_utc": null,
        "details_panel": {},
        "rules": [],
        "children": [
          {
            "object": "block",
            "block_id": "4a1f9665-cbcb-4392-b7e5-18d15474d811",
            "type": "field",
            "app_id": 90217,
            "record_layout_id": "3f2daccd-000a-45e4-ad5b-e21068f40801",
            "platform": "desktop",
            "parent": {
              "type": "block",
              "block_id": "03830eb6-baa0-4165-8295-9fb1248dab34"
            },
            "has_children": false,
            "version": 2,
            "created_on": "2026-12-19 17:06:23",
            "created_on_utc": "2026-12-19 16:06:23",
            "last_modified_on": "2026-12-19 17:10:07",
            "last_modified_on_utc": "2026-12-19 16:10:07",
            "created_by": null,
            "last_modified_by": {
              "type": "user",
              "user_id": 503867,
              "name": "Juliet Adams"
            },
            "deleted_on": null,
            "deleted_on_utc": null,
            "field": {
              "field_id": 964967,
              "display": "always_shown",
              "label": [
                {
                  "type": "text",
                  "text": {
                    "content": "Stage",
                    "link": null
                  },
                  "annotations": {
                    "bold": false,
                    "italic": false,
                    "strikethrough": false,
                    "underline": false,
                    "code": false,
                    "color": "default"
                  },
                  "plain_text": "Stage"
                }
              ],
              "sync_with_field": true,
              "top_description": [
                {
                  "type": "text",
                  "text": {
                    "content": "",
                    "link": null
                  },
                  "annotations": {
                    "bold": false,
                    "italic": false,
                    "strikethrough": false,
                    "underline": false,
                    "code": false,
                    "color": "default"
                  },
                  "plain_text": ""
                }
              ],
              "bottom_description": [
                {
                  "type": "text",
                  "text": {
                    "content": "",
                    "link": null
                  },
                  "annotations": {
                    "bold": false,
                    "italic": false,
                    "strikethrough": false,
                    "underline": false,
                    "code": false,
                    "color": "default"
                  },
                  "plain_text": ""
                }
              ],
              "style": {
                "show_top_description": false,
                "show_bottom_description": false
              }
            },
            "rules": []
          }
        ]
      }
    ]
  },
  "system_blocks": [
    {
      "object": "block",
      "block_id": "fcee92b6-25d2-478e-99a0-11ef0ffc4c43",
      "type": "references",
      "app_id": 90217,
      "record_layout_id": "3f2daccd-000a-45e4-ad5b-e21068f40801",
      "platform": "desktop",
      "parent": {
        "type": "block",
        "block_id": "bde36790-4f3a-474d-b2e4-05d3f25e9c35"
      },
      "has_children": false,
      "version": 1,
      "created_on": "2026-12-19 17:06:23",
      "created_on_utc": "2026-12-19 16:06:23",
      "last_modified_on": "2026-12-19 17:06:23",
      "last_modified_on_utc": "2026-12-19 16:06:23",
      "created_by": null,
      "last_modified_by": null,
      "deleted_on": null,
      "deleted_on_utc": null,
      "references": {
        "label": [
          {
            "type": "text",
            "text": {
              "content": "Related records",
              "link": null
            },
            "annotations": {
              "bold": false,
              "italic": false,
              "strikethrough": false,
              "underline": false,
              "code": false,
              "color": "default"
            },
            "plain_text": "Related records"
          }
        ],
        "style": {
          "relation_load_limit": 5,
          "enabled_references": [],
          "group_load_limit": 10
        }
      },
      "rules": []
    }
  ]
}
```

The example is shortened. `children` shows the first block of the tree and the details panel with its first child only.

The response has the same shape as [Retrieve the blocks of an app](https://developers.tapeapp.com/docs/api/resource/block/retrieve-the-page-of-an-app). The root has the type `record_layout`, and every block carries `record_layout_id` and `platform`. The tree's references block is in `system_blocks`.

**General behavior**

-   Each record layout has a `desktop` tree and a `mobile` tree. Find their root blocks in `root_block_ids` of the [record layout](https://developers.tapeapp.com/docs/api/resource/record-layout).
-   Only the desktop tree has a details panel. It stays the last child of the root.
-   With a custom mobile layout, the mobile tree is edited on its own. While it holds no blocks, phones show the desktop tree.
-   Deleted blocks are left out.

**Requirements:** `apps:read`, and view access to the app. Works with a personal access token, an OAuth access token or an existing user API key. Automation API keys are refused.

**Path parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `record_layout_id` | `string` | Required. ID of the record layout. |

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `platform` | `string` | `desktop` or `mobile` (default `desktop`). |

## Next steps

[

Record layout

the record layout object.

](https://developers.tapeapp.com/docs/api/resource/record-layout)[

Batch update blocks

change the blocks of a layout.

](https://developers.tapeapp.com/docs/api/resource/block/batch-update-blocks)[

Retrieve record layouts

find the layouts of an app.

](https://developers.tapeapp.com/docs/api/resource/record-layout/retrieve-record-layouts)
