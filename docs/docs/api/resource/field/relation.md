# Relation field

> Use a relation field to link a record to records of other database apps.

Use a relation field to link a record to records of other database apps.

Tape has two relation field types. Both are the **Relation** field in Tape:

-   `single_relation` holds one related record.
-   `multi_relation` holds several related records. Set `only_allow_single_entry` to limit it to one record in Tape.

A relation field has the [common field properties](https://developers.tapeapp.com/docs/api/resource/field/overview#common-properties) and `settings`. They hold the apps it can link to, how the linked records look and which records a new record links by default. To read and write the related records of a record, see [Relation field value](https://developers.tapeapp.com/docs/api/resource/field-value/relation).

*Relation field object*

```json
{
  "field_id": 1,
  "external_id": "belongs_to_epic",
  "slug": "belongs_to_epic",
  "label": "Belongs to Epic",
  "type": "app",
  "field_type": "single_relation",
  "config": {
    "label": "Belongs to Epic",
    "slug": "belongs_to_epic",
    "external_id": "belongs_to_epic",
    "description": "The epic this issue belongs to.",
    "show_description": true,
    "required": true,
    "always_hidden": false,
    "hidden_if_empty": false,
    "primary": true,
    "settings": {
      "multiple": false,
      "sorting": "custom",
      "default_value": [],
      "referenced_apps": [
        {
          "app_id": 2,
          "app": {
            "app_id": 2,
            "icon": "assignment",
            "name": "Epics",
            "slug": "epics",
            "external_id": "epics",
            "record_name": "Epic",
            "item_name": "Epic",
            "workspace_id": 1,
            "config": {
              "name": "Epics",
              "icon": "assignment",
              "record_name": "Epic",
              "workspace_id": 1
            }
          },
          "display": {
            "title_first": true,
            "show_labels": true,
            "field_ids": [5, 6]
          }
        }
      ]
    }
  }
}
```

| Property | Type | Description | Example value |
| --- | --- | --- | --- |
| `type` | `string` | `"app"` for both relation field types. | `"app"` |
| `field_type` | `string` | `"single_relation"` or `"multi_relation"`. | `"single_relation"` |
| `config.settings.multiple` (read-only) | `boolean` | Whether the field holds several records. `false` for `single_relation`, and for a `multi_relation` field with `"only_allow_single_entry": true`. | `false` |
| `config.settings.only_allow_single_entry` | `boolean` | `multi_relation` only. Whether the Tape app lets the field hold at most one record. Record requests through the API aren't checked, see [Rules the Tape app enforces](https://developers.tapeapp.com/docs/api/resource/field/overview#rules-the-tape-app-enforces). Default: `false`. | `false` |
| `config.settings.sorting` | `string` | Order in which Tape lists the linked apps: `"custom"` (the order of `referenced_apps`, default), `"alphabetical"` or `"alphabetical_reverse"` (by app name). | `"custom"` |
| `config.settings.default_value` | `array` | IDs of the records that a record created in the Tape app links to, `[]` for none. Each record belongs to one of the linked apps, is visible to you, and isn't a record template or a draft. At most one record for `single_relation` and for a field limited to one entry. See [Default values](https://developers.tapeapp.com/docs/api/resource/field/overview#default-values). | `[]` |
| `config.settings.referenced_apps` | `array` | The apps whose records the field can link to. |  |
| `config.settings.referenced_apps[].app_id` | `number` | ID of a linked app. Required when you create or change the field. See [Where do I find the app ID?](https://developers.tapeapp.com/docs/api/resource/app#find-app-and-field-ids). | `2` |
| `config.settings.referenced_apps[].view_id` | `number` | ID of a view of the linked app. Its filters limit the records you can select in Tape. Appears only if the field has a view. | `5` |
| `config.settings.referenced_apps[].app` (read-only) | `object` | A short preview of the linked app with `app_id`, `icon`, `name`, `slug`, `record_name`, `workspace_id` and `config`. `external_id` and `item_name` repeat `slug` and `record_name` for older integrations. Its `icon` is a plain string from an older icon setting, see [Icon of a record's app](https://developers.tapeapp.com/docs/api/resource/icon#icon-of-a-records-app). |  |
| `config.settings.referenced_apps[].display` | `object` | How Classic, the record experience before Tape 2.0, shows the linked records of this database app in the field. In Tape 2.0, set this in the [style of the field block](https://developers.tapeapp.com/docs/api/resource/block#style-keys-of-a-field-block). Missing when the database app uses Tape's defaults. See [Display settings](#display-settings). | `{ "show_labels": true }` |

Find the view IDs with [Retrieve views for an app](https://developers.tapeapp.com/docs/api/resource/app#retrieve-views-for-an-app). Create and change views with the [view endpoints](https://developers.tapeapp.com/docs/api/resource/view) or in Tape.

### Display settings

`display` describes one linked app. Every property is optional. A property you leave out counts as not set, so send at least `title_first` and `field_ids`.

| Property | Type | Description |
| --- | --- | --- |
| `title_first` | `boolean` | Whether Tape shows the primary field of the linked app first, also after the app's primary field changes. With `true`, the primary field replaces the first field in `field_ids` if the list doesn't contain it. Without `title_first`, the primary field shows first only if `field_ids` contains it. |
| `show_labels` | `boolean` | Whether Tape labels each shown value with the name of its field. Default: `false`. |
| `field_ids` | `array` | IDs of the fields of the linked app that Tape shows for each linked record. |
| `field_order` | `array` | The order in which Tape shows the fields of the linked app. |
| `full_line_field_ids` | `array` | Shown fields that take a whole line. The first shown field never does. |

Every field ID belongs to the linked app. Sending `display` replaces the display setting of that app as a whole. In an update, leaving out `display` keeps it, and `null` resets it to Tape's defaults.

### Not in the API

The search filters of a relation field and the record template of a linked app aren't part of the API. You can't read or write them through it. Set them in the field settings in Tape. An update through the API keeps them, except for a linked app you remove. Its search filters and its record template go with it.

## App creation

Use the [create app endpoint](https://developers.tapeapp.com/docs/api/resource/app#create-an-app) to create relation fields together with a new app.

`POST https://api.tapeapp.com/v1/app`

**cURL**

*Request*

```shell

curl -X POST https://api.tapeapp.com/v1/app/ \
  -H "Authorization: Bearer $TAPE_TOKEN" \
  -H "Content-Type: application/json" \
  --data '{
    "workspace_id": 1,
    "name": "Development-Issues",
    "item_name": "Issue",
    "fields": [
      {
        "field_type": "single_relation",
        "config": {
          "label": "Belongs to Epic",
          "description": "The epic this issue belongs to.",
          "required": true,
          "settings": {
            "referenced_apps": [
              {
                "app_id": 2,
                "display": {
                  "title_first": true,
                  "show_labels": true,
                  "field_ids": [5, 6]
                }
              }
            ]
          }
        }
      }
    ]
  }'
```

**JSON**

*Request*

```json
{
  "workspace_id": 1,
  "name": "Development-Issues",
  "item_name": "Issue",
  "fields": [
    {
      "field_type": "single_relation",
      "config": {
        "label": "Belongs to Epic",
        "description": "The epic this issue belongs to.",
        "required": true,
        "settings": {
          "referenced_apps": [
            {
              "app_id": 2,
              "display": {
                "title_first": true,
                "show_labels": true,
                "field_ids": [5, 6]
              }
            }
          ]
        }
      }
    }
  ]
}
```

*Response*

```json
{
  "app_id": 1,
  "workspace_id": 1,
  "workspace_name": "Product",
  "slug": "development-issues",
  "external_id": "development-issues",
  "name": "Development-Issues",
  "record_name": "Issue",
  "item_name": "Issue",
  "type": "database",
  "position": 0,
  "config": {
    "item_name": "Issue",
    "name": "Development-Issues"
  },
  "fields": [
    {
      "field_id": 1,
      "external_id": "belongs_to_epic",
      "slug": "belongs_to_epic",
      "label": "Belongs to Epic",
      "type": "app",
      "field_type": "single_relation",
      "config": {
        "label": "Belongs to Epic",
        "slug": "belongs_to_epic",
        "external_id": "belongs_to_epic",
        "description": "The epic this issue belongs to.",
        "show_description": true,
        "required": true,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": true,
        "settings": {
          "multiple": false,
          "sorting": "custom",
          "default_value": [],
          "referenced_apps": [
            {
              "app_id": 2,
              "app": {
                "app_id": 2,
                "icon": "assignment",
                "name": "Epics",
                "slug": "epics",
                "external_id": "epics",
                "record_name": "Epic",
                "item_name": "Epic",
                "workspace_id": 1,
                "config": {
                  "name": "Epics",
                  "icon": "assignment",
                  "record_name": "Epic",
                  "workspace_id": 1
                }
              },
              "display": {
                "title_first": true,
                "show_labels": true,
                "field_ids": [5, 6]
              }
            }
          ]
        }
      }
    }
  ],
  "root_block_id": null,
  "form": null,
  "hide_name": true,
  "hide_name_sidebar_navigation": false
}
```

The example creates an issues app in the workspace with ID `1`. The app gets a `single_relation` field "Belongs to Epic" that links to the "Epics" app with ID `2`. In Classic, the record experience before Tape 2.0, each linked epic shows the fields with IDs `5` and `6` of the "Epics" app, with their labels. Field `5` is the primary field of that app. Create a `multi_relation` field the same way.

Find the workspace ID with [Retrieve workspaces](https://developers.tapeapp.com/docs/api/resource/workspace#retrieve-workspaces).

**General behavior**

-   Each object in `referenced_apps` needs an `app_id`. `view_id` and `display` are optional, and linked apps with and without `view_id` can be mixed. `view_id` must be a number.
-   Without `sorting`, the field uses `"custom"`. Without `only_allow_single_entry`, a new `multi_relation` field holds several records.
-   `default_value` applies to records created in the Tape app. Records you create through the API don't get it.
-   Without `primary`, Tape makes the first field of the request the primary field. Here, that's "Belongs to Epic".
-   A new field with a `description` shows it as help text (`show_description` is `true`). Send `"show_description": false` to hide it.

**Requirements:** `apps:edit`, a workspace role that may edit apps in the workspace, and at least **Can view** access to the linked apps. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

-   A `view_id` that doesn't exist, belongs to another app, was deleted, or is a private view of another user returns `400`. The message reads, for example, `View with id 5 does not belong to App with id 2`.
-   A field ID in `display` that isn't a field of the linked app returns `400`.
-   A record in `default_value` that isn't in a linked app, isn't visible to you, or is a record template or a draft returns `400`. More than one record on a field limited to one record returns `400`.
-   The same ID twice in `default_value`, `field_ids`, `field_order` or `full_line_field_ids` returns `400`.

## App update

Use the [update app endpoint](https://developers.tapeapp.com/docs/api/resource/app#update-an-app) to create new relation fields in an app or to change existing ones.

`PUT https://api.tapeapp.com/v1/app/{appId}`

**cURL**

*Request*

```shell

curl -X PUT https://api.tapeapp.com/v1/app/1 \
  -H "Authorization: Bearer $TAPE_TOKEN" \
  -H "Content-Type: application/json" \
  --data '{
    "fields": [
      {
        "field_id": 1,
        "config": {
          "label": "Belongs to",
          "description": "The epic or sprint this issue belongs to.",
          "required": true,
          "settings": {
            "sorting": "alphabetical",
            "referenced_apps": [
              {
                "app_id": 2,
                "view_id": 4
              },
              {
                "app_id": 3,
                "view_id": 5
              }
            ]
          }
        }
      }
    ]
  }'
```

**JSON**

*Request*

```json
{
  "fields": [
    {
      "field_id": 1,
      "config": {
        "label": "Belongs to",
        "description": "The epic or sprint this issue belongs to.",
        "required": true,
        "settings": {
          "sorting": "alphabetical",
          "referenced_apps": [
            {
              "app_id": 2,
              "view_id": 4
            },
            {
              "app_id": 3,
              "view_id": 5
            }
          ]
        }
      }
    }
  ]
}
```

*Response*

```json
{
  "app_id": 1,
  "workspace_id": 1,
  "workspace_name": "Product",
  "slug": "development-issues",
  "external_id": "development-issues",
  "name": "Development-Issues",
  "record_name": "Issue",
  "item_name": "Issue",
  "type": "database",
  "position": 0,
  "config": {
    "item_name": "Issue",
    "name": "Development-Issues"
  },
  "fields": [
    {
      "field_id": 1,
      "external_id": "belongs_to_epic",
      "slug": "belongs_to_epic",
      "label": "Belongs to",
      "type": "app",
      "field_type": "single_relation",
      "config": {
        "label": "Belongs to",
        "slug": "belongs_to_epic",
        "external_id": "belongs_to_epic",
        "description": "The epic or sprint this issue belongs to.",
        "show_description": true,
        "required": true,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": true,
        "settings": {
          "multiple": false,
          "sorting": "alphabetical",
          "default_value": [],
          "referenced_apps": [
            {
              "app_id": 2,
              "view_id": 4,
              "app": {
                "app_id": 2,
                "icon": "assignment",
                "name": "Epics",
                "slug": "epics",
                "external_id": "epics",
                "record_name": "Epic",
                "item_name": "Epic",
                "workspace_id": 1,
                "config": {
                  "name": "Epics",
                  "icon": "assignment",
                  "record_name": "Epic",
                  "workspace_id": 1
                }
              },
              "display": {
                "title_first": true,
                "show_labels": true,
                "field_ids": [5, 6]
              }
            },
            {
              "app_id": 3,
              "view_id": 5,
              "app": {
                "app_id": 3,
                "icon": "assignment",
                "name": "Sprints",
                "slug": "sprints",
                "external_id": "sprints",
                "record_name": "Sprint",
                "item_name": "Sprint",
                "workspace_id": 1,
                "config": {
                  "name": "Sprints",
                  "icon": "assignment",
                  "record_name": "Sprint",
                  "workspace_id": 1
                }
              }
            }
          ]
        }
      }
    }
  ],
  "root_block_id": null,
  "form": null,
  "hide_name": true,
  "hide_name_sidebar_navigation": false
}
```

The example changes the field "Belongs to Epic" (ID `1`) of the issues app. It renames the field to "Belongs to", adds the "Sprints" app with ID `3` and lists the linked apps by name. The views with ID `4` for "Epics" and ID `5` for "Sprints" limit the records you can select. The request leaves out `display` for "Epics", so its display setting stays.

Change a `multi_relation` field the same way. Find the app ID and the field IDs in the [Developer view of the app](https://developers.tapeapp.com/docs/api/resource/app#find-app-and-field-ids).

**General behavior**

-   A field with `field_id` updates that field. A field without `field_id` creates a new field and needs a `field_type`.
-   When you send `referenced_apps`, send all linked apps, not only the ones you add. Tape removes linked apps that aren't in the list, together with their display settings. Send `[]` or `null` to remove all linked apps.
-   Without `referenced_apps`, or without `settings`, the linked apps and their display settings stay as they are.
-   For each linked app, `display` replaces its display setting, `null` resets it, and leaving it out keeps it.
-   A linked app that stays in the list keeps its view when you leave out `view_id` or send `null`. To remove the view of a linked app, remove the app in one request and add it again without `view_id` in the next.
-   Settings you leave out, such as `sorting`, `only_allow_single_entry` and `default_value`, stay as they are. Sending `default_value` replaces the whole list. Send `null` or `[]` to remove it.
-   Renaming a field keeps its `slug`. The renamed field "Belongs to" still has the slug `belongs_to_epic`.
-   Send `required`, `always_hidden` and `hidden_if_empty` with every field you update. Tape sets left-out switches to `false`. Without `description` and `show_description`, the help text stays as it is. See [Create and update fields](https://developers.tapeapp.com/docs/api/resource/field/overview#create-and-update-fields).
-   Fields that aren't in the request stay unchanged.

**Requirements:** `apps:edit`, **Full access** to the app, and at least **Can view** access to the linked apps. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

-   Every field you update needs `config.label`, even if the label stays the same. Without it, Tape rejects the request with `400` and `input_validation`. The message reads, for example, `Invalid input: data/fields/0/config must have required property 'label'`.
-   A `view_id` that doesn't exist, belongs to another app, was deleted, or is a private view of another user returns `400`. The message reads, for example, `View with id 5 does not belong to App with id 2`.
-   A field ID that a request adds to `display` and that isn't a field of the linked app returns `400`.
-   A record that a request adds to `default_value` and that isn't in a linked app, isn't visible to you, or is a record template or a draft returns `400`.
-   The same ID twice in `default_value`, `field_ids`, `field_order` or `full_line_field_ids` returns `400`.

## Next steps

[

Relation field value

read and write the related records of a record.

](https://developers.tapeapp.com/docs/api/resource/field-value/relation)[

Find relatable records

search for records you can add to a relation field.

](https://developers.tapeapp.com/docs/api/resource/record#find-relatable-records-for-a-relation-field)[

View

create the views that limit the records you can select.

](https://developers.tapeapp.com/docs/api/resource/view)[

Field

the properties all field types share.

](https://developers.tapeapp.com/docs/api/resource/field/overview)[

App

create, update and delete apps with their fields.

](https://developers.tapeapp.com/docs/api/resource/app)[

Capabilities

what `apps:edit` allows.

](https://developers.tapeapp.com/docs/api/capabilities)
