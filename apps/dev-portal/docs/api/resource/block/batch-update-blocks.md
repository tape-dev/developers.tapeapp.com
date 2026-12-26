---
id: batch-update-blocks
title: Batch update blocks
sidebar_label: Batch update blocks
description: "Run several block commands as a single change. Either all of them apply or none."
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';
import Link from '@docusaurus/Link';

Use this endpoint to run several block commands in one dashboard, form or record layout tree as a single change. Either all of them apply or none.

<EndpointBadge method="POST" url="https://api.tapeapp.com/v1/block/batch/app/{app_id}" />

<EndpointBadge method="POST" url="https://api.tapeapp.com/v1/block/batch/record-layout/{record_layout_id}" />

The first endpoint works on the blocks of a dashboard or form app. The second works on one tree of a record layout and takes `platform` (`desktop` or `mobile`, default `desktop`) as a query parameter. Both take the optional query parameter `reject_access_widening`. See [Query parameters](#query-parameters).

The example adds a heading and a text block to a dashboard and colors the heading. It inserts a block after the heading, moves an existing block to the top and deletes the text block that its first command created.

<Tabs defaultValue="curl">

<TabItem value="curl" label="cURL">
<ContextCodeBlock language="shell" title='Request'>
{`curl -X POST #BASE_URL/v1/block/batch/app/90219 \\
  -H "Authorization: Bearer $TAPE_TOKEN" \\
  -H "Content-Type: application/json" \\
  --data '{
    "commands": [
      {
        "type": "create",
        "create": {
          "parent": {
            "block_id": "d6f9ce8f-3f94-4792-96e0-338b1c8037ca"
          },
          "children": [
            {
              "type": "heading_2",
              "key": "next-steps",
              "heading_2": {
                "rich_text": [
                  {
                    "type": "text",
                    "text": {
                      "content": "Next steps"
                    }
                  }
                ]
              }
            },
            {
              "type": "text",
              "key": "draft",
              "text": {
                "rich_text": [
                  {
                    "type": "text",
                    "text": {
                      "content": "Draft"
                    }
                  }
                ]
              }
            }
          ],
          "position": {
            "type": "end"
          }
        }
      },
      {
        "type": "update",
        "update": {
          "block": {
            "key": "next-steps"
          },
          "heading_2": {
            "style": {
              "color": "blue"
            }
          }
        }
      },
      {
        "type": "create",
        "create": {
          "parent": {
            "block_id": "d6f9ce8f-3f94-4792-96e0-338b1c8037ca"
          },
          "children": [
            {
              "type": "text",
              "key": "call",
              "text": {
                "rich_text": [
                  {
                    "type": "text",
                    "text": {
                      "content": "Call the customer"
                    }
                  }
                ]
              }
            }
          ],
          "position": {
            "type": "after_block",
            "after_block": {
              "key": "next-steps"
            }
          }
        }
      },
      {
        "type": "move",
        "move": {
          "block": {
            "block_id": "a14324f0-d0db-4428-975b-9a6fb07f9fc3"
          },
          "parent": {
            "block_id": "d6f9ce8f-3f94-4792-96e0-338b1c8037ca"
          },
          "position": {
            "type": "start"
          }
        }
      },
      {
        "type": "delete",
        "delete": {
          "block": {
            "key": "draft"
          }
        }
      }
    ]
  }'
`}
</ContextCodeBlock>
</TabItem>

<TabItem value="json" label="JSON">

```json title="Request"
{
  "commands": [
    {
      "type": "create",
      "create": {
        "parent": {
          "block_id": "d6f9ce8f-3f94-4792-96e0-338b1c8037ca"
        },
        "children": [
          {
            "type": "heading_2",
            "key": "next-steps",
            "heading_2": {
              "rich_text": [
                {
                  "type": "text",
                  "text": {
                    "content": "Next steps"
                  }
                }
              ]
            }
          },
          {
            "type": "text",
            "key": "draft",
            "text": {
              "rich_text": [
                {
                  "type": "text",
                  "text": {
                    "content": "Draft"
                  }
                }
              ]
            }
          }
        ],
        "position": {
          "type": "end"
        }
      }
    },
    {
      "type": "update",
      "update": {
        "block": {
          "key": "next-steps"
        },
        "heading_2": {
          "style": {
            "color": "blue"
          }
        }
      }
    },
    {
      "type": "create",
      "create": {
        "parent": {
          "block_id": "d6f9ce8f-3f94-4792-96e0-338b1c8037ca"
        },
        "children": [
          {
            "type": "text",
            "key": "call",
            "text": {
              "rich_text": [
                {
                  "type": "text",
                  "text": {
                    "content": "Call the customer"
                  }
                }
              ]
            }
          }
        ],
        "position": {
          "type": "after_block",
          "after_block": {
            "key": "next-steps"
          }
        }
      }
    },
    {
      "type": "move",
      "move": {
        "block": {
          "block_id": "a14324f0-d0db-4428-975b-9a6fb07f9fc3"
        },
        "parent": {
          "block_id": "d6f9ce8f-3f94-4792-96e0-338b1c8037ca"
        },
        "position": {
          "type": "start"
        }
      }
    },
    {
      "type": "delete",
      "delete": {
        "block": {
          "key": "draft"
        }
      }
    }
  ]
}
```

</TabItem>
</Tabs>

```json title="Response"
{
  "results": [
    {
      "type": "create",
      "blocks": [
        {
          "object": "block",
          "block_id": "05b6b1e8-95e5-479d-891e-681b73c9bdbc",
          "type": "heading_2",
          "app_id": 90219,
          "parent": {
            "type": "block",
            "block_id": "d6f9ce8f-3f94-4792-96e0-338b1c8037ca"
          },
          "has_children": false,
          "version": 2,
          "created_on": "2026-12-19 17:08:13",
          "created_on_utc": "2026-12-19 16:08:13",
          "last_modified_on": "2026-12-19 17:08:13",
          "last_modified_on_utc": "2026-12-19 16:08:13",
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
                  "content": "Next steps",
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
                "plain_text": "Next steps"
              }
            ],
            "style": {
              "color": "blue"
            }
          },
          "rules": []
        },
        {
          "object": "block",
          "block_id": "3489f731-bd47-4cb5-ad38-f3d3d11beba7",
          "type": "text",
          "app_id": 90219,
          "parent": {
            "type": "block",
            "block_id": "d6f9ce8f-3f94-4792-96e0-338b1c8037ca"
          },
          "has_children": false,
          "version": 2,
          "created_on": "2026-12-19 17:08:13",
          "created_on_utc": "2026-12-19 16:08:13",
          "last_modified_on": "2026-12-19 17:08:13",
          "last_modified_on_utc": "2026-12-19 16:08:13",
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
          "deleted_on": "2026-12-19 17:08:13",
          "deleted_on_utc": "2026-12-19 16:08:13",
          "text": {
            "rich_text": [
              {
                "type": "text",
                "text": {
                  "content": "Draft",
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
                "plain_text": "Draft"
              }
            ]
          },
          "rules": []
        }
      ]
    },
    {
      "type": "update",
      "block": {
        "object": "block",
        "block_id": "05b6b1e8-95e5-479d-891e-681b73c9bdbc",
        "type": "heading_2",
        "app_id": 90219,
        "parent": {
          "type": "block",
          "block_id": "d6f9ce8f-3f94-4792-96e0-338b1c8037ca"
        },
        "has_children": false,
        "version": 2,
        "created_on": "2026-12-19 17:08:13",
        "created_on_utc": "2026-12-19 16:08:13",
        "last_modified_on": "2026-12-19 17:08:13",
        "last_modified_on_utc": "2026-12-19 16:08:13",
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
                "content": "Next steps",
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
              "plain_text": "Next steps"
            }
          ],
          "style": {
            "color": "blue"
          }
        },
        "rules": []
      }
    },
    {
      "type": "create",
      "blocks": [
        {
          "object": "block",
          "block_id": "98b93ef5-18e7-44e2-b6e4-1345c4e3cf06",
          "type": "text",
          "app_id": 90219,
          "parent": {
            "type": "block",
            "block_id": "d6f9ce8f-3f94-4792-96e0-338b1c8037ca"
          },
          "has_children": false,
          "version": 2,
          "created_on": "2026-12-19 17:08:13",
          "created_on_utc": "2026-12-19 16:08:13",
          "last_modified_on": "2026-12-19 17:08:13",
          "last_modified_on_utc": "2026-12-19 16:08:13",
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
                  "content": "Call the customer",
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
                "plain_text": "Call the customer"
              }
            ]
          },
          "rules": []
        }
      ]
    },
    {
      "type": "move",
      "block": {
        "object": "block",
        "block_id": "a14324f0-d0db-4428-975b-9a6fb07f9fc3",
        "type": "text",
        "app_id": 90219,
        "parent": {
          "type": "block",
          "block_id": "d6f9ce8f-3f94-4792-96e0-338b1c8037ca"
        },
        "has_children": false,
        "version": 6,
        "created_on": "2026-12-19 17:07:06",
        "created_on_utc": "2026-12-19 16:07:06",
        "last_modified_on": "2026-12-19 17:08:13",
        "last_modified_on_utc": "2026-12-19 16:08:13",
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
                "content": "Updated every morning.",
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
              "plain_text": "Updated every morning."
            }
          ]
        },
        "rules": []
      }
    },
    {
      "type": "delete",
      "block": {
        "object": "block",
        "block_id": "3489f731-bd47-4cb5-ad38-f3d3d11beba7",
        "type": "text",
        "app_id": 90219,
        "parent": {
          "type": "block",
          "block_id": "d6f9ce8f-3f94-4792-96e0-338b1c8037ca"
        },
        "has_children": false,
        "version": 2,
        "created_on": "2026-12-19 17:08:13",
        "created_on_utc": "2026-12-19 16:08:13",
        "last_modified_on": "2026-12-19 17:08:13",
        "last_modified_on_utc": "2026-12-19 16:08:13",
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
        "deleted_on": "2026-12-19 17:08:13",
        "deleted_on_utc": "2026-12-19 16:08:13",
        "text": {
          "rich_text": [
            {
              "type": "text",
              "text": {
                "content": "Draft",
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
              "plain_text": "Draft"
            }
          ]
        },
        "rules": []
      },
      "position": {
        "type": "after_block",
        "after_block": {
          "block_id": "98b93ef5-18e7-44e2-b6e4-1345c4e3cf06"
        }
      }
    }
  ],
  "block_ids_by_key": {
    "next-steps": "05b6b1e8-95e5-479d-891e-681b73c9bdbc",
    "draft": "3489f731-bd47-4cb5-ad38-f3d3d11beba7",
    "call": "98b93ef5-18e7-44e2-b6e4-1345c4e3cf06"
  }
}
```

The response is `{ results, block_ids_by_key }`, with one result per command in command order. A `create` result is `{ "type": "create", "blocks": […] }`. An `update`, `move` or `restore` result is `{ "type": "…", "block": { … } }`. A `delete` result is `{ "type": "delete", "block": { … }, "position": { … } }`, where `position` is where the block sat before the delete. If the block was already deleted, `position` no longer shows its old place, so keep the result of the delete that removed it. Each result shows the blocks as they are after the whole batch. In the example, the first result shows the draft text block already deleted.

## Use cases

### Delete a block and put it back in place {#delete-and-restore-in-place}

A batch can put a deleted block back in its old place in one step. With the endpoints for a single block you need two, [restore](/docs/api/resource/block/restore-a-block) it and then [move](/docs/api/resource/block/move-a-block) it, and you have to know the old place yourself. A `delete` command returns the block's `position`. This batch deletes the heading that follows the text block `a14324f0-d0db-4428-975b-9a6fb07f9fc3`:

```json title="Request"
{
  "commands": [
    {
      "type": "delete",
      "delete": {
        "block": {
          "block_id": "9274bea3-2941-4b8b-bcc8-83d0dacfcc77"
        }
      }
    }
  ]
}
```

Its result carries this `position`:

```json title="position of the delete result"
{
  "type": "after_block",
  "after_block": {
    "block_id": "a14324f0-d0db-4428-975b-9a6fb07f9fc3"
  }
}
```

A later batch restores the heading with that `position`, and it comes back right after the text block. Without `position`, it would go to the end of its parent. If you deleted several blocks, restore them in the reverse order, the last deleted block first. Each `position` describes the place at the moment its block was deleted, without the blocks deleted before it.

```json title="Request"
{
  "commands": [
    {
      "type": "restore",
      "restore": {
        "block": {
          "block_id": "9274bea3-2941-4b8b-bcc8-83d0dacfcc77"
        },
        "position": {
          "type": "after_block",
          "after_block": {
            "block_id": "a14324f0-d0db-4428-975b-9a6fb07f9fc3"
          }
        }
      }
    }
  ]
}
```

### Delete a block only if it didn't change

`DELETE /v1/block/{block_id}` takes no body. To delete a block only if nobody changed it since you read it, send a batch `delete` with the `version` you read as `if_version`:

```json title="Request"
{
  "commands": [
    {
      "type": "delete",
      "delete": {
        "block": {
          "block_id": "98b93ef5-18e7-44e2-b6e4-1345c4e3cf06"
        },
        "if_version": 2
      }
    }
  ]
}
```

If the block changed, the whole batch is refused with `409` and nothing is deleted. See [Versions](/docs/api/resource/block#versions).

`if_version` checks that one block, not the blocks inside it. To delete a container only if nothing in it changed, add a `delete` command with its own `if_version` for every block below it to the same batch. Put the container first. Then restoring the container alone brings its children back too. A child that is deleted before its container doesn't come back with it.

### Change a record layout and name blocks by field

This batch works on the desktop tree of a record layout (`POST /v1/block/batch/record-layout/3f2daccd-000a-45e4-ad5b-e21068f40801?platform=desktop`). It adds a heading and a details panel, then moves the field blocks of the fields `964967` and `964965` into the panel. It names them by `field_id`, without reading the tree first.

```json title="Request"
{
  "commands": [
    {
      "type": "create",
      "create": {
        "parent": {
          "block_id": "bde36790-4f3a-474d-b2e4-05d3f25e9c35"
        },
        "children": [
          {
            "type": "heading_2",
            "key": "deal-heading",
            "heading_2": {
              "rich_text": [
                {
                  "type": "text",
                  "text": {
                    "content": "Deal"
                  }
                }
              ]
            }
          },
          {
            "type": "details_panel",
            "key": "panel",
            "details_panel": {}
          }
        ],
        "position": {
          "type": "start"
        }
      }
    },
    {
      "type": "move",
      "move": {
        "block": {
          "field_id": 964967
        },
        "parent": {
          "key": "panel"
        }
      }
    },
    {
      "type": "move",
      "move": {
        "block": {
          "field_id": 964965
        },
        "parent": {
          "key": "panel"
        }
      }
    }
  ]
}
```

The details panel was created at the start of the root, but Tape keeps it as the root's last child.

### Build a custom mobile layout

With `mobile_layout_mode: "custom"` on the [record layout](/docs/api/resource/record-layout), the mobile tree is edited on its own. This batch fills the empty mobile tree (`?platform=mobile`) with a heading and two field blocks:

```json title="Request"
{
  "commands": [
    {
      "type": "create",
      "create": {
        "parent": {
          "block_id": "b11caa30-a3c8-4e9f-b9f5-cf681d4b245f"
        },
        "children": [
          {
            "type": "heading_2",
            "key": "h",
            "heading_2": {
              "rich_text": [
                {
                  "type": "text",
                  "text": {
                    "content": "Deal"
                  }
                }
              ]
            }
          },
          {
            "type": "field",
            "key": "stage",
            "field": {
              "field_id": 964967
            }
          },
          {
            "type": "field",
            "key": "value",
            "field": {
              "field_id": 964965
            }
          }
        ]
      }
    }
  ]
}
```

As long as the mobile tree holds no blocks, phones show the desktop tree. Once it holds blocks, phones show the mobile tree.

**General behavior**

- Commands run in order. If any command is refused, nothing changes.
- A command names a block in one of three ways. This applies to its `block`, a `parent` and the `after_block` of a position.
  - `{ "block_id": "…" }` names any block of the same tree.
  - `{ "key": "…" }` names a block that an earlier command of the same batch created.
  - `{ "field_id": 964967 }` names the field block of that field in a form or record layout. It is looked up in the tree as the earlier commands of the batch left it.
- A field without a block in the tree, or one you can't see, returns `not_found`. A field with more than one block in the tree returns `invalid_reference`. Name that block by `block_id`.
- A field block has no children, so `field_id` never names a `parent`. It never names the block of a `restore`.
- `restore` brings back a block deleted earlier, with its children, under its old parent. Pass the `position` the `delete` result returned to put it back where it was. Without one, the block goes to the end of its parent. If the block that `position` names was deleted or moved away since, the restore is refused with `invalid_reference`. Keep the delete result, because no read lists deleted blocks.
- Column widths aren't restored. When a column comes back, all columns of its list get an equal share.
- A restore takes no `if_version` and is refused while the parent is deleted. Restoring a block that isn't deleted changes nothing, so a retry is safe.
- Every block a `restore` brings back is checked as if it were set anew. A report among them that ignores record permissions needs the rights to set that. A token limited to selected apps must include the apps the report reads.
- A callout can't be created, moved or restored. A `delete` of a callout, or of a block that holds one, can't be undone through the API.
- `update`, `move` and `delete` take an optional `if_version`, which is compared with the version the block had when the batch started. One stale version refuses the whole batch with `409`.

**Requirements:** `apps:edit`, and **Full access** to the app. To create a field in a form, you also need **Full access** to the form's data source app. Works with a personal access token, an OAuth access token or an existing user API key. Automation API keys are refused.

**Path parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `app_id` | `integer` | First endpoint. ID of the dashboard or form app. |
| `record_layout_id` | `string` | Second endpoint. ID of the record layout. |

**Body parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `commands` | `Array` | Required. The commands, `create` (`parent`, `children`, `position`), `update` (`block` plus the fields of [Update a block](/docs/api/resource/block/update-a-block)), `move` (`block`, `parent`, `position`, `if_version`), `delete` (`block`, `if_version`) and `restore` (`block`, `position`). `position` and `if_version` are always optional. Without `position`, the blocks go to the end of the parent. |

<Link id="query-parameters" />

**Query parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `platform` | `string` | Record layouts only. The tree to change, `desktop` (default) or `mobile`. |
| `reject_access_widening` | `boolean` | Default `false`. With `true`, Tape refuses the batch and applies nothing if it would let more people see data, or delete what the API can't restore. See [Reject access widening](#reject-access-widening). |

### Reject access widening {#reject-access-widening}

`reject_access_widening=true` is a safeguard for a client that acts for a person, such as an AI agent. It is not a permission. The same token can send the batch without it. With it, Tape refuses a batch with `400` (`dev_api_access_widening_rejected`) and applies nothing when the batch would do one of these:

- Newly set `ignore_record_permissions` on a report, or keep it while what the report reads or computes changes. A new title or a move passes.
- Create or restore a report that ignores record permissions, also inside a block that comes back.
- Delete such a report, or a block that holds one, because the restore would be refused.
- Delete a callout, or a block that holds one, because the API can't restore a callout.

Reports sit on dashboards only, so on a record layout the parameter refuses only the deletion of a callout.

The `errors` list names each refused change:

```json title="Response"
{
  "status_code": 400,
  "endpoint": "/v1/block/batch/app/90219",
  "error_code": "dev_api_access_widening_rejected",
  "error_message": "The request would widen who can see or add data and was sent with reject_access_widening=true, so nothing was applied; a person makes such a change in Tape (1 error): /commands/0/update/report/ignore_record_permissions: ignore_record_permissions makes report block 068a0835-fcb3-402e-b173-ac957200a234 show every record it reads to everyone who can see the report, whatever their own access. A person turns it on in Tape.",
  "errors": [
    {
      "pointer": "/commands/0/update/report/ignore_record_permissions",
      "code": "operation_not_allowed",
      "message": "ignore_record_permissions makes report block 068a0835-fcb3-402e-b173-ac957200a234 show every record it reads to everyone who can see the report, whatever their own access. A person turns it on in Tape."
    }
  ]
}
```

**Where it works**

| Endpoint | What it refuses |
| :-- | :-- |
| Both batch endpoints on this page | The changes above |
| [Create an app](/docs/api/resource/app#create-an-app) | A first report that ignores record permissions, and a form with a `submission_access_level` other than `no_access` |
| [Update an app](/docs/api/resource/app#update-an-app) | A new `submission_access_level` other than `no_access`, and any change of a form's `data_source_app_id` |
| [Create a record layout](/docs/api/resource/record-layout/create-a-record-layout) | Nothing today. The parameter is accepted |

**What it doesn't stop**

- It doesn't stop deleting fields or options. For that, send `reject_deletions=true` to [Update an app](/docs/api/resource/app#reject-deletions).
- It doesn't stop deleting or overwriting blocks that can be restored or changed back. To protect a block that someone else may have changed, send `if_version`.
- The endpoints for a single block don't take it. Send your changes as a batch if you want the check.
- Assigning, pinning or deleting a record layout isn't covered.

## Next steps

- [Errors](/docs/api/resource/block#errors): what each error code means.
- [Retrieve the blocks of an app](/docs/api/resource/block/retrieve-the-page-of-an-app): read the blocks before you change them.
- [Retrieve a record layout](/docs/api/resource/block/retrieve-a-record-layout): read a layout tree before you change it.
- [Record layout](/docs/api/resource/record-layout): how the records of a database app are arranged.
