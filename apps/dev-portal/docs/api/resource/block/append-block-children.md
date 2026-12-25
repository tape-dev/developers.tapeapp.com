---
id: append-block-children
title: Append block children
sidebar_label: Append block children
description: "Create blocks under a block that holds children, nested to any depth up to the nesting limit, all in one call."
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';
import Link from '@docusaurus/Link';

Use this endpoint to create blocks under a block that holds children. Children may hold children of their own, nested to any depth up to the nesting limit in [Limits](/docs/api/resource/block#limits), and all of them are created in one call.

<EndpointBadge method="POST" url="https://api.tapeapp.com/v1/block/{block_id}/children" />

The example adds a heading and two columns of reports to the end of the dashboard with the root block `d6f9ce8f-3f94-4792-96e0-338b1c8037ca`. The reports read the team view `189635` of the database app `90217`. The pie chart groups the deals by the single select field `964967`.

<Tabs defaultValue="curl">

<TabItem value="curl" label="cURL">
<ContextCodeBlock language="shell" title='Request'>
{`curl -X POST #BASE_URL/v1/block/d6f9ce8f-3f94-4792-96e0-338b1c8037ca/children \\
  -H "Authorization: Bearer $TAPE_TOKEN" \\
  -H "Content-Type: application/json" \\
  --data '{
    "children": [
      {
        "type": "heading_1",
        "key": "title",
        "heading_1": {
          "rich_text": [
            {
              "type": "text",
              "text": {
                "content": "Pipeline"
              }
            }
          ]
        }
      },
      {
        "type": "column_list",
        "column_list": {
          "style": {
            "column_gap": "medium"
          }
        },
        "children": [
          {
            "type": "column",
            "column": {},
            "children": [
              {
                "type": "report",
                "report": {
                  "report_type": "number",
                  "app_id": 90217,
                  "view_id": 189635,
                  "field_id": 964965,
                  "aggregation": "sum",
                  "title": [
                    {
                      "type": "text",
                      "text": {
                        "content": "Pipeline value"
                      }
                    }
                  ]
                }
              }
            ]
          },
          {
            "type": "column",
            "column": {},
            "children": [
              {
                "type": "report",
                "key": "by-stage",
                "report": {
                  "report_type": "pie_chart",
                  "app_id": 90217,
                  "view_id": 189635,
                  "field_id": 964966,
                  "aggregation": "count",
                  "group_by_field_id": 964967,
                  "title": [
                    {
                      "type": "text",
                      "text": {
                        "content": "Deals by stage"
                      }
                    }
                  ]
                }
              }
            ]
          }
        ]
      }
    ],
    "position": {
      "type": "end"
    }
  }'
`}
</ContextCodeBlock>
</TabItem>

<TabItem value="json" label="JSON">

```json title="Request"
{
  "children": [
    {
      "type": "heading_1",
      "key": "title",
      "heading_1": {
        "rich_text": [
          {
            "type": "text",
            "text": {
              "content": "Pipeline"
            }
          }
        ]
      }
    },
    {
      "type": "column_list",
      "column_list": {
        "style": {
          "column_gap": "medium"
        }
      },
      "children": [
        {
          "type": "column",
          "column": {},
          "children": [
            {
              "type": "report",
              "report": {
                "report_type": "number",
                "app_id": 90217,
                "view_id": 189635,
                "field_id": 964965,
                "aggregation": "sum",
                "title": [
                  {
                    "type": "text",
                    "text": {
                      "content": "Pipeline value"
                    }
                  }
                ]
              }
            }
          ]
        },
        {
          "type": "column",
          "column": {},
          "children": [
            {
              "type": "report",
              "key": "by-stage",
              "report": {
                "report_type": "pie_chart",
                "app_id": 90217,
                "view_id": 189635,
                "field_id": 964966,
                "aggregation": "count",
                "group_by_field_id": 964967,
                "title": [
                  {
                    "type": "text",
                    "text": {
                      "content": "Deals by stage"
                    }
                  }
                ]
              }
            }
          ]
        }
      ]
    }
  ],
  "position": {
    "type": "end"
  }
}
```

</TabItem>
</Tabs>

```json title="Response"
{
  "blocks": [
    {
      "object": "block",
      "block_id": "9274bea3-2941-4b8b-bcc8-83d0dacfcc77",
      "type": "heading_1",
      "app_id": 90219,
      "parent": {
        "type": "block",
        "block_id": "d6f9ce8f-3f94-4792-96e0-338b1c8037ca"
      },
      "has_children": false,
      "version": 2,
      "created_on": "2026-12-19 17:06:38",
      "created_on_utc": "2026-12-19 16:06:38",
      "last_modified_on": "2026-12-19 17:06:38",
      "last_modified_on_utc": "2026-12-19 16:06:38",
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
      "heading_1": {
        "rich_text": [
          {
            "type": "text",
            "text": {
              "content": "Pipeline",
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
            "plain_text": "Pipeline"
          }
        ]
      },
      "rules": []
    }
  ],
  "block_ids_by_key": {
    "title": "9274bea3-2941-4b8b-bcc8-83d0dacfcc77",
    "by-stage": "d1d6cf19-d02e-4dd6-9b49-5c67846da7f7"
  }
}
```

The example is shortened. `blocks` shows the heading only, without the column list and its reports.

The response is `{ blocks, block_ids_by_key }`. `blocks` lists the created blocks in order, with their children nested. `block_ids_by_key` maps every `key` you sent to the new block's ID.

## Use cases

### Add toggles, lists and a section

This request adds a text block, a table of contents, a toggle heading that holds a numbered list with a nested bulleted item, and a section that starts closed:

```json title="Request"
{
  "children": [
    {
      "type": "text",
      "key": "note",
      "text": {
        "rich_text": [
          {
            "type": "text",
            "text": {
              "content": "Updated every morning."
            }
          }
        ]
      }
    },
    {
      "type": "table_of_contents",
      "key": "toc",
      "table_of_contents": {}
    },
    {
      "type": "toggle",
      "key": "how",
      "toggle": {
        "rich_text": [
          {
            "type": "text",
            "text": {
              "content": "How we count"
            }
          }
        ],
        "style": {
          "heading": "heading_2"
        }
      },
      "children": [
        {
          "type": "numbered_list_item",
          "key": "step1",
          "numbered_list_item": {
            "rich_text": [
              {
                "type": "text",
                "text": {
                  "content": "Every deal in the team view counts once."
                }
              }
            ]
          },
          "children": [
            {
              "type": "bulleted_list_item",
              "bulleted_list_item": {
                "rich_text": [
                  {
                    "type": "text",
                    "text": {
                      "content": "Lost deals count too."
                    }
                  }
                ]
              }
            }
          ]
        },
        {
          "type": "numbered_list_item",
          "numbered_list_item": {
            "rich_text": [
              {
                "type": "text",
                "text": {
                  "content": "Values are summed per stage."
                }
              }
            ]
          }
        }
      ]
    },
    {
      "type": "section",
      "key": "notes",
      "section": {
        "title": [
          {
            "type": "text",
            "text": {
              "content": "Notes for the team"
            }
          }
        ],
        "style": {
          "icon": {
            "type": "emoji",
            "emoji": "📌"
          },
          "heading": "small",
          "default_state": "collapsed"
        }
      },
      "children": [
        {
          "type": "text",
          "text": {
            "rich_text": [
              {
                "type": "text",
                "text": {
                  "content": "Shown while the section is open."
                }
              }
            ]
          }
        }
      ]
    }
  ]
}
```

```json title="Response"
{
  "blocks": [
    {
      "object": "block",
      "block_id": "75ca07ee-bf66-4c3d-b8df-d4fd54a8f301",
      "type": "section",
      "app_id": 90219,
      "parent": {
        "type": "block",
        "block_id": "d6f9ce8f-3f94-4792-96e0-338b1c8037ca"
      },
      "has_children": true,
      "version": 2,
      "created_on": "2026-12-19 17:07:06",
      "created_on_utc": "2026-12-19 16:07:06",
      "last_modified_on": "2026-12-19 17:07:06",
      "last_modified_on_utc": "2026-12-19 16:07:06",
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
      "section": {
        "title": [
          {
            "type": "text",
            "text": {
              "content": "Notes for the team",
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
            "plain_text": "Notes for the team"
          }
        ],
        "style": {
          "icon": {
            "type": "emoji",
            "emoji": "📌"
          },
          "heading": "small",
          "default_state": "collapsed"
        }
      },
      "rules": [],
      "children": [
        {
          "object": "block",
          "block_id": "833b74ea-f500-49ce-a94d-af7dac3cc2ff",
          "type": "text",
          "app_id": 90219,
          "parent": {
            "type": "block",
            "block_id": "75ca07ee-bf66-4c3d-b8df-d4fd54a8f301"
          },
          "has_children": false,
          "version": 2,
          "created_on": "2026-12-19 17:07:06",
          "created_on_utc": "2026-12-19 16:07:06",
          "last_modified_on": "2026-12-19 17:07:06",
          "last_modified_on_utc": "2026-12-19 16:07:06",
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
          "text": {
            "rich_text": [
              {
                "type": "text",
                "text": {
                  "content": "Shown while the section is open.",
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
                "plain_text": "Shown while the section is open."
              }
            ]
          },
          "rules": []
        }
      ]
    }
  ],
  "block_ids_by_key": {
    "note": "a14324f0-d0db-4428-975b-9a6fb07f9fc3",
    "toc": "4478f499-8fc6-40c2-8cc1-23dec8d57a78",
    "how": "16703950-6777-43ce-8718-edacc8af7a64",
    "step1": "eeef47d5-9c09-4685-9fab-61309e99d493",
    "notes": "75ca07ee-bf66-4c3d-b8df-d4fd54a8f301"
  }
}
```

The example is shortened. `blocks` shows the section only. See [Toggle](/docs/api/resource/block#toggle), [Section](/docs/api/resource/block#section), [Lists](/docs/api/resource/block#lists) and [Table of contents](/docs/api/resource/block#table-of-contents).

### Add fields to a form

This request adds a heading and field blocks to the form whose root block is `6fa33c75-f2e0-4b9c-b390-af03dcea818d` and whose data source is the app `90217`. The budget field block is shown only while the stage field holds the option `833501`. The last block creates a new `multi_text` field "Notes" in the data source. For that you also need **Full access** to the data source app, not only to the form. A token limited to selected apps must include it.

```json title="Request"
{
  "children": [
    {
      "type": "heading_1",
      "heading_1": {
        "rich_text": [
          {
            "type": "text",
            "text": {
              "content": "Tell us about your project"
            }
          }
        ]
      }
    },
    {
      "type": "field",
      "key": "name",
      "field": {
        "field_id": 964966
      }
    },
    {
      "type": "field",
      "key": "stage",
      "field": {
        "field_id": 964967,
        "display": "required"
      }
    },
    {
      "type": "field",
      "key": "budget",
      "field": {
        "field_id": 964965,
        "label": [
          {
            "type": "text",
            "text": {
              "content": "Budget"
            }
          }
        ],
        "style": {
          "label_position": "top"
        }
      },
      "rules": [
        {
          "filter": {
            "operator": "and",
            "conditions": [
              {
                "type": "field",
                "field_id": 964967,
                "match_type": "is_any_of",
                "values": [
                  {
                    "type": "option",
                    "option_id": 833501
                  }
                ]
              }
            ]
          },
          "actions": [
            {
              "type": "show_block"
            }
          ]
        }
      ]
    },
    {
      "type": "field",
      "key": "notes",
      "field": {
        "create": {
          "field_type": "multi_text",
          "config": {
            "label": "Notes"
          }
        }
      }
    }
  ]
}
```

```json title="Response"
{
  "blocks": [
    {
      "object": "block",
      "block_id": "a347ca93-b75a-418d-9c6f-982a7984bb81",
      "type": "field",
      "app_id": 90237,
      "parent": {
        "type": "block",
        "block_id": "6fa33c75-f2e0-4b9c-b390-af03dcea818d"
      },
      "has_children": false,
      "version": 2,
      "created_on": "2026-12-19 17:09:21",
      "created_on_utc": "2026-12-19 16:09:21",
      "last_modified_on": "2026-12-19 17:09:21",
      "last_modified_on_utc": "2026-12-19 16:09:21",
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
      "field": {
        "field_id": 964965,
        "display": "always_shown",
        "label": [
          {
            "type": "text",
            "text": {
              "content": "Budget",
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
            "plain_text": "Budget"
          }
        ],
        "sync_with_field": false,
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
          "label_position": "top"
        }
      },
      "rules": [
        {
          "rule_id": "b50b2546-eadd-41da-b581-2887f4925619",
          "disabled": false,
          "always_apply": false,
          "filter": {
            "operator": "and",
            "conditions": [
              {
                "type": "field",
                "condition_id": "117f7f53-44b9-4e55-8afd-b6999f349807",
                "field_id": 964967,
                "match_type": "is_any_of",
                "values": [
                  {
                    "type": "option",
                    "option_id": 833501
                  }
                ]
              }
            ],
            "disabled": false
          },
          "actions": [
            {
              "type": "show_block",
              "action_id": "54cac139-1d6a-46a2-8a88-6f881f6389a4",
              "disabled": false
            }
          ],
          "is_broken": false
        }
      ]
    }
  ],
  "block_ids_by_key": {
    "name": "363ff557-c4ab-44b0-a4f3-1c74d30f8798",
    "stage": "5a33a911-2212-4f1a-87a1-de7e65803096",
    "budget": "a347ca93-b75a-418d-9c6f-982a7984bb81",
    "notes": "0ec0a32e-54f5-417f-9ae8-ee58a0565baa"
  }
}
```

The example is shortened. `blocks` shows the budget field block only, with the rule as a read returns it.

**General behavior**

- All blocks are created, or none.
- Children can be nested to any depth up to the nesting limit. A deeper request is refused with `400` and nothing is created.
- A `key` is a name you choose. It can't be empty, and each key can appear only once in the request. Tape doesn't store it.
- Without `position`, the blocks go to the end of the parent's children.
- A block that Tape doesn't let you create is refused, for example a root, a system block or a callout. Callouts are created in the Tape app only.

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or an existing user API key. Automation API keys are refused.

**Path parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `block_id` | `string` | Required. ID of the block that gets the new children, for example the root block of a dashboard. |

**Body parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `children` | `Array` | Required. The blocks to create, in order. Each block is `{ type, <type>, key?, rules?, children? }`. |
| `position` | `object` | Where the blocks go among the parent's children. `{ "type": "end" }`, `{ "type": "start" }` or `{ "type": "after_block", "after_block": { "block_id": "…" } }` (default `end`). |

## Next steps

- [Retrieve block children](/docs/api/resource/block/retrieve-block-children): read what you added.
- [Batch update blocks](/docs/api/resource/block/batch-update-blocks): create, change and move blocks in one change.
- [Block types](/docs/api/resource/block#block-types): what each block type takes.
- [Where blocks may sit](/docs/api/resource/block#where-blocks-may-sit): which parent takes which block.
