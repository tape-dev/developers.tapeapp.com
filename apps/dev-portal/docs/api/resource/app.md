---
id: app
title: App
sidebar_label: App
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';
import Link from '@docusaurus/Link';

Use these endpoints to create, read, update and delete the apps of a workspace.

An *app* belongs to exactly one workspace. A database app holds records of one kind. A dashboard app and a form app are made of blocks, which you read and edit with the [Block resource](/docs/api/resource/block) (beta). To find an app by name across all workspaces, use the [Search resource](/docs/api/resource/search).

:::info Which capability do I need?
Endpoints that read apps need `apps:read`. Endpoints that change apps need `apps:edit`. See [Capabilities](/docs/api/capabilities).
:::

<Link id="find-app-and-field-ids" />

:::tip Where do I find the app ID and field IDs?
In Tape, open the app menu (**Follow, export and more…**) and select **Developer**. It shows the **Workspace ID**, the **App ID** and, for each field, its **Field ID** and **External ID** (the field's slug). To see **Developer**, you need **Full access** to the app, or for a form to its data source. A dashboard doesn't have this entry. Through the API, [Retrieve all available apps](#retrieve-all-available-apps) returns every `app_id`, and [Retrieve a single app](#retrieve-a-single-app) returns the `field_id` and `slug` of every field.
:::

## The app object

[Retrieve a single app](#retrieve-a-single-app), [Create an app](#create-an-app) and [Update an app](#update-an-app) return the full app object with all its fields:

```json title="App"
{
  "app_id": 1,
  "workspace_id": 1,
  "workspace_name": "CRM",
  "slug": "contacts",
  "external_id": "contacts",
  "name": "Contacts",
  "record_name": "Contact",
  "item_name": "Contact",
  "type": "database",
  "description": "A simple contact app.",
  "position": 0,
  "config": {
    "description": "A simple contact app.",
    "item_name": "Contact",
    "name": "Contacts",
    "icon": {
      "type": "graphic",
      "id": "contacts"
    },
    "item_icon": {
      "type": "graphic",
      "id": "person"
    }
  },
  "fields": [
    {
      "field_id": 1,
      "slug": "name",
      "external_id": "name",
      "label": "Name",
      "type": "text",
      "field_type": "single_text",
      "config": {
        "label": "Name",
        "slug": "name",
        "external_id": "name",
        "description": "The full name of the contact.",
        "show_description": true,
        "required": true,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": true,
        "settings": {
          "formatted": false,
          "format": "plain",
          "default_value": null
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

The list endpoints [Retrieve apps for a workspace](#retrieve-apps-for-a-workspace) and [Retrieve all available apps](#retrieve-all-available-apps) return a preview of each app: the same properties without `fields`, `root_block_id`, `form`, `hide_name` and `hide_name_sidebar_navigation`.

| Property | Type | Description | Example value |
| --- | --- | --- | --- |
| `app_id` | number | The app ID. | `1` |
| `workspace_id` | number | The workspace the app belongs to. | `1` |
| `workspace_name` | string | Name of that workspace. | `"CRM"` |
| `slug` | string | Slug of the app, unique in its workspace. | `"contacts"` |
| `external_id` | string | *Deprecated.* Same as `slug`. | `"contacts"` |
| `name` | string | Name of the app. | `"Contacts"` |
| `record_name` | string | Name of one record, for example `Contact`. | `"Contact"` |
| `item_name` | string | *Deprecated.* Same as `record_name`. | `"Contact"` |
| `type` | `"database"` \| `"dashboard"` \| `"form"` | The kind of app. Untyped and legacy apps return `"database"`. A dashboard or form app is made of blocks. | `"database"` |
| `description` | string | Description of the app. Missing when the app has no description. | `"A simple contact app."` |
| `position` | number | Position of the app in its workspace. | `0` |
| `config` | object | Copy of `description`, `item_name` and `name`, plus `icon` and `item_icon` when set. See [Icon](/docs/api/resource/icon). | `{ "name": "Contacts", "item_name": "Contact" }` |
| `fields` | array | Every field of the app, in the order of the app. See [The field object](#the-field-object). | `[{ "field_id": 1, … }]` |
| `root_block_id` | string \| null | *Beta.* The root block of a dashboard or form app, whose children are the app's blocks. `null` for a database app, whose blocks live in its [record layouts](/docs/api/resource/record-layout). See [Block](/docs/api/resource/block). | `null` |
| `form` | object \| null | *Beta.* The settings of a form app. `null` for a database or dashboard app. See [Form settings](#form-settings). | `null` |
| `hide_name` | boolean | `true` if the app hides its title (its icon and name above the content) while its workspace shows its apps as tabs. Phones show the title regardless of this setting. | `true` |
| `hide_name_sidebar_navigation` | boolean | `true` if the app hides its title while its workspace lists its apps in the sidebar. Phones show the title regardless of this setting. | `false` |

### The field object

Each entry in `fields` describes one field. The format of `config.settings` depends on the field type. See [Fields](/docs/api/resource/field/overview).

| Property | Type | Description | Example value |
| --- | --- | --- | --- |
| `field_id` | number | The field ID. | `1` |
| `slug` | string | Slug of the field, unique in its app. Use it as a key in the `fields` of a record. | `"name"` |
| `external_id` | string | *Deprecated.* Same as `slug`. | `"name"` |
| `label` | string | Name of the field. | `"Name"` |
| `field_type` | string | The field type. It tells single and multi fields apart, for example `single_category` and `multi_category`. | `"single_text"` |
| `type` | string | The data type, the same for single and multi fields. Prefer `field_type`. | `"text"` |
| `config.label` | string | Same as `label`. | `"Name"` |
| `config.slug` | string | Same as `slug`. | `"name"` |
| `config.external_id` | string | *Deprecated.* Same as `slug`. | `"name"` |
| `config.description` | string | Help text of the field. Missing when the field has none. | `"The full name of the contact."` |
| `config.show_description` | boolean | `true` if records show the help text. Without `show_description`, a new field with a `description` gets `true`. For updates, see [Fields](/docs/api/resource/field/overview#create-and-update-fields). | `true` |
| `config.required` | boolean | `true` if every record needs a value. | `true` |
| `config.always_hidden` | boolean | `true` if every record hides the field. | `false` |
| `config.hidden_if_empty` | boolean | `true` if records hide the field while it has no value. | `false` |
| `config.primary` | boolean | `true` for the primary field. Its value names each record. Some database apps have no primary field. | `true` |
| `config.icon` | object | Icon of the field. Missing when the field has none. See [Field icon](/docs/api/resource/field/overview#field-icon). | `{ "type": "graphic", "id": "person" }` |
| `config.settings` | object | Settings of the field type. | `{ "formatted": false, "format": "plain", "default_value": null }` |

<Link id="form-settings" />

### Form settings

:::caution Beta
Creating dashboard and form apps through the API and changing their form settings is part of the beta [Block API](/docs/api/resource/block). Dashboards and forms in the Tape app are not in beta.
:::

A form app creates records in a database app, its *data source*. Its `form` object holds these settings:

| Property | Type | Description | Example value |
| --- | --- | --- | --- |
| `data_source_app_id` | number \| null | The database app the form creates records in. `null` while none is chosen. | `12` |
| `display_type` | `"standard"` \| `"full_page"` | Whether the form is shown in its standard frame or fills the whole browser window. | `"full_page"` |
| `submission_access_level` | string | What a person who submits the form may do with their record afterwards: `no_access`, `can_view`, `can_comment`, `can_edit`, `can_share` or `full_access`. | `"can_view"` |
| `dynamic_height` | boolean | `true` if the embed code makes the embedded form grow with its content instead of using a fixed height. | `true` |

**General behavior**

- Setting or changing the data source needs **Full access** to that app, because everyone who can open the form can then create records in it.
- Setting `submission_access_level` needs that level on the data source yourself.
- You can send back a data source and level that the form already has without those rights. The `form` of an app you read can be sent back to [Update an app](#update-an-app) unchanged.
- The data source can't change while the form still has field blocks of the old data source. The error names those blocks.
- Changing the data source resets `submission_access_level` to `no_access`, unless the same request sets it.
- A data source can't be removed. `data_source_app_id: null` is accepted only while the form has none.

## Retrieve apps for a workspace

Use this endpoint to list all apps of one workspace.

<EndpointBadge method="GET" url="https://api.tapeapp.com/v1/app/workspace/{workspace_id}" />

<ContextCodeBlock language="shell" title='Request'>
{`curl #BASE_URL/v1/app/workspace/200 \\
  -H "Authorization: Bearer $TAPE_TOKEN"`}
</ContextCodeBlock>

<ContextCodeBlock language="json" title='Response'>
{`{
  "total": 2,
  "apps": [
    {
      "app_id": 1,
      "workspace_id": 200,
      "workspace_name": "Task management",
      "slug": "tasks",
      "external_id": "tasks",
      "name": "Tasks",
      "record_name": "Task",
      "item_name": "Task",
      "type": "database",
      "position": 0,
      "config": {
        "item_name": "Task",
        "name": "Tasks"
      }
    },
    {
      "app_id": 2,
      "workspace_id": 200,
      "workspace_name": "Task management",
      "slug": "projects",
      "external_id": "projects",
      "name": "Projects",
      "record_name": "Project",
      "item_name": "Project",
      "type": "database",
      "position": 1,
      "config": {
        "item_name": "Project",
        "name": "Projects"
      }
    }
  ]
}`}
</ContextCodeBlock>

The example lists the apps of the workspace with ID `200`, without their fields. To read the fields, retrieve the app by its ID.

**Requirements:** `apps:read`. Works with a personal access token, an OAuth access token or a user API key.

## Retrieve all available apps

Use this endpoint to list the apps of all workspaces you have access to.

<EndpointBadge method="GET" url="https://api.tapeapp.com/v1/app" />

<ContextCodeBlock language="shell" title='Request'>
{`curl #BASE_URL/v1/app \\
  -H "Authorization: Bearer $TAPE_TOKEN"`}
</ContextCodeBlock>

<ContextCodeBlock language="json" title='Response'>
{`{
  "total": 3,
  "apps": [
    {
      "app_id": 1,
      "workspace_id": 200,
      "workspace_name": "Task management",
      "slug": "tasks",
      "external_id": "tasks",
      "name": "Tasks",
      "record_name": "Task",
      "item_name": "Task",
      "type": "database",
      "position": 0,
      "config": {
        "item_name": "Task",
        "name": "Tasks"
      }
    },
    {
      "app_id": 2,
      "workspace_id": 200,
      "workspace_name": "Task management",
      "slug": "projects",
      "external_id": "projects",
      "name": "Projects",
      "record_name": "Project",
      "item_name": "Project",
      "type": "database",
      "position": 1,
      "config": {
        "item_name": "Project",
        "name": "Projects"
      }
    },
    {
      "app_id": 3,
      "workspace_id": 300,
      "workspace_name": "CRM",
      "slug": "contacts",
      "external_id": "contacts",
      "name": "Contacts",
      "record_name": "Contact",
      "item_name": "Contact",
      "type": "database",
      "position": 0,
      "config": {
        "item_name": "Contact",
        "name": "Contacts"
      }
    }
  ]
}`}
</ContextCodeBlock>

Every app carries `workspace_id` and `workspace_name`. The response doesn't contain the fields.

**Requirements:** `apps:read`. Works with a personal access token, an OAuth access token or a user API key.

## Retrieve a single app

Use this endpoint to read one app together with all its fields.

<EndpointBadge method="GET" url="https://api.tapeapp.com/v1/app/{app_id}" />

<ContextCodeBlock language="shell" title='Request'>
{`curl #BASE_URL/v1/app/1 \\
  -H "Authorization: Bearer $TAPE_TOKEN"`}
</ContextCodeBlock>

<ContextCodeBlock language="json" title='Response'>
{`{
  "app_id": 1,
  "workspace_id": 1,
  "workspace_name": "CRM",
  "slug": "contacts",
  "external_id": "contacts",
  "name": "Contacts",
  "record_name": "Contact",
  "item_name": "Contact",
  "type": "database",
  "description": "A simple contact app.",
  "position": 0,
  "config": {
    "description": "A simple contact app.",
    "item_name": "Contact",
    "name": "Contacts",
    "icon": {
      "type": "graphic",
      "id": "contacts"
    },
    "item_icon": {
      "type": "graphic",
      "id": "person"
    }
  },
  "fields": [
    {
      "field_id": 10,
      "external_id": "name",
      "slug": "name",
      "label": "Name",
      "type": "text",
      "field_type": "single_text",
      "config": {
        "label": "Name",
        "slug": "name",
        "external_id": "name",
        "description": "The full name of the contact.",
        "show_description": true,
        "required": true,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": true,
        "settings": {
          "formatted": false,
          "format": "plain",
          "default_value": null
        }
      }
    },
    {
      "field_id": 20,
      "external_id": "notes",
      "slug": "notes",
      "label": "Notes",
      "type": "text",
      "field_type": "multi_text",
      "config": {
        "label": "Notes",
        "slug": "notes",
        "external_id": "notes",
        "description": "Notes about the contact.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": false,
        "settings": {
          "formatted": true,
          "format": "html",
          "default_value": null
        }
      }
    }
  ],
  "root_block_id": null,
  "form": null,
  "hide_name": true,
  "hide_name_sidebar_navigation": false
}`}
</ContextCodeBlock>

The response is the full [app object](#the-app-object), with every field of the app and all its settings. For a dashboard or form app, `root_block_id` names its root block, and a form app also returns its [form settings](#form-settings).

**Requirements:** `apps:read`. Works with a personal access token, an OAuth access token, a user API key or an automation API key.

## Retrieve views for an app

Use this endpoint to list the public views of an app.

<EndpointBadge method="GET" url="https://api.tapeapp.com/v1/app/{app_id}/views" />

<ContextCodeBlock language="shell" title='Request'>
{`curl #BASE_URL/v1/app/1/views \\
  -H "Authorization: Bearer $TAPE_TOKEN"`}
</ContextCodeBlock>

<ContextCodeBlock language="json" title='Response'>
{`{
  "views": [
    {
      "id": 500,
      "view_id": 500,
      "name": "Open Tasks",
      "app_id": 1,
      "is_default": true,
      "layout": "list",
      "private": false
    },
    {
      "id": 501,
      "view_id": 501,
      "name": "Completed Tasks",
      "app_id": 1,
      "is_default": false,
      "layout": "table",
      "private": false
    }
  ],
  "total": 2
}`}
</ContextCodeBlock>

Each entry is a *preview* with the ID, name, layout and default flag of the view. To read the full definition of a view, or to create, update, promote or delete views, use the [View resource](/docs/api/resource/view).

**Requirements:** `apps:read`. Works with a personal access token, an OAuth access token, a user API key or an automation API key.

<a id="create-app"></a>

## Create an app

Use this endpoint to create an app in a workspace, with or without fields.

<EndpointBadge method="POST" url="https://api.tapeapp.com/v1/app" />

The example creates a contacts app in the workspace with ID `1`. The app gets a `single_text` field "Name" and a `multi_text` field "Notes".

<Tabs defaultValue="curl">

<TabItem value="curl" label="cURL">
<ContextCodeBlock language="shell" title='Request'>
{`curl -X POST #BASE_URL/v1/app/ \\
  -H "Authorization: Bearer $TAPE_TOKEN" \\
  -H "Content-Type: application/json" \\
  --data '{
    "workspace_id": 1,
    "name": "Contacts",
    "item_name": "Contact",
    "description": "A simple contact app.",
    "icon": {
      "id": "contacts",
      "type": "graphic"
    },
    "item_icon": {
      "id": "person",
      "type": "graphic"
    },
    "fields": [
      {
        "field_type": "single_text",
        "config": {
          "label": "Name",
          "description": "The full name of the contact.",
          "required": true
        }
      },
      {
        "field_type": "multi_text",
        "config": {
          "label": "Notes",
          "description": "Notes about the contact.",
          "required": false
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
  "workspace_id": 1,
  "name": "Contacts",
  "item_name": "Contact",
  "description": "A simple contact app.",
  "icon": {
    "id": "contacts",
    "type": "graphic"
  },
  "item_icon": {
    "id": "person",
    "type": "graphic"
  },
  "fields": [
    {
      "field_type": "single_text",
      "config": {
        "label": "Name",
        "description": "The full name of the contact.",
        "required": true
      }
    },
    {
      "field_type": "multi_text",
      "config": {
        "label": "Notes",
        "description": "Notes about the contact.",
        "required": false
      }
    }
  ]
}
```

</TabItem>
</Tabs>

```json title="Response"
{
  "app_id": 1,
  "workspace_id": 1,
  "workspace_name": "CRM",
  "slug": "contacts",
  "external_id": "contacts",
  "name": "Contacts",
  "record_name": "Contact",
  "item_name": "Contact",
  "type": "database",
  "description": "A simple contact app.",
  "position": 0,
  "config": {
    "description": "A simple contact app.",
    "item_name": "Contact",
    "name": "Contacts",
    "icon": {
      "type": "graphic",
      "id": "contacts"
    },
    "item_icon": {
      "type": "graphic",
      "id": "person"
    }
  },
  "fields": [
    {
      "field_id": 10,
      "external_id": "name",
      "slug": "name",
      "label": "Name",
      "type": "text",
      "field_type": "single_text",
      "config": {
        "label": "Name",
        "slug": "name",
        "external_id": "name",
        "description": "The full name of the contact.",
        "show_description": true,
        "required": true,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": true,
        "settings": {
          "formatted": false,
          "format": "plain",
          "default_value": null
        }
      }
    },
    {
      "field_id": 20,
      "external_id": "notes",
      "slug": "notes",
      "label": "Notes",
      "type": "text",
      "field_type": "multi_text",
      "config": {
        "label": "Notes",
        "slug": "notes",
        "external_id": "notes",
        "description": "Notes about the contact.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": false,
        "settings": {
          "formatted": true,
          "format": "html",
          "default_value": null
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

The response has status `201` and contains the new app with all its fields.

<Link id="create-dashboard-or-form" />

### Create a dashboard or form app (beta)

Set `type` to `dashboard` or `form` to create an app that is made of blocks. The response carries its `root_block_id`. You add blocks with `children` in the same request, or later with [Append block children](/docs/api/resource/block/append-block-children).

The example creates a form in the workspace with ID `1` that creates records in the contacts app (ID `1`). Its first blocks are a heading, a short text and the fields "First Name" (ID `30`, required in the form) and "Last Name" (ID `40`). Tape adds the form's submit button.

```json title="Request"
{
  "workspace_id": 1,
  "name": "Contact request",
  "item_name": "Request",
  "type": "form",
  "form": {
    "data_source_app_id": 1,
    "display_type": "full_page"
  },
  "children": [
    {
      "type": "heading_1",
      "heading_1": {
        "rich_text": [
          {
            "type": "text",
            "text": {
              "content": "Get in touch"
            }
          }
        ]
      }
    },
    {
      "type": "text",
      "text": {
        "rich_text": [
          {
            "type": "text",
            "text": {
              "content": "We answer within one working day."
            }
          }
        ]
      }
    },
    {
      "type": "field",
      "key": "first",
      "field": {
        "field_id": 30,
        "display": "required"
      }
    },
    {
      "type": "field",
      "key": "last",
      "field": {
        "field_id": 40
      }
    }
  ]
}
```

```json title="Response"
{
  "app_id": 2,
  "workspace_id": 1,
  "workspace_name": "CRM",
  "slug": "contact-request",
  "external_id": "contact-request",
  "name": "Contact request",
  "record_name": "Request",
  "item_name": "Request",
  "type": "form",
  "position": 1,
  "config": {
    "item_name": "Request",
    "name": "Contact request"
  },
  "fields": [],
  "root_block_id": "0e42c8e4-9379-4d7b-8472-a1f9842e9a3b",
  "form": {
    "data_source_app_id": 1,
    "display_type": "full_page",
    "submission_access_level": "no_access",
    "dynamic_height": false
  },
  "hide_name": false,
  "hide_name_sidebar_navigation": false,
  "block_ids_by_key": {
    "first": "8c2ab180-961a-4f02-a233-1a003efef4f7",
    "last": "09bf8867-8c1d-428f-8240-da50ccb63f3e"
  }
}
```

Each block you give a `key` returns its new ID in `block_ids_by_key`. The response has `block_ids_by_key` only when the request has `children`. To read the new blocks, use [Retrieve the blocks of an app](/docs/api/resource/block/retrieve-the-page-of-an-app).

For a dashboard, send `"type": "dashboard"` without `form`. Its `children` can hold reports, see [Block](/docs/api/resource/block).

### Copy an app {#copy-an-app}

An app you read can be sent back to this endpoint to create a copy of it:

1. Read the app with [Retrieve a single app](#retrieve-a-single-app).
2. Give it a new `name`. To create the copy in another workspace, change `workspace_id` too.
3. Take calculation fields out of `fields`, because they can't be created together with an app.
4. Send the result to this endpoint.
5. Add the calculation fields to the copy with [Update an app](#update-an-app).

This request copies a contacts app with one field. Everything except `name` is as it was read:

```json title="Request"
{
  "app_id": 1,
  "workspace_id": 1,
  "workspace_name": "CRM",
  "slug": "contacts",
  "external_id": "contacts",
  "name": "Contacts copy",
  "record_name": "Contact",
  "item_name": "Contact",
  "type": "database",
  "description": "A simple contact app.",
  "position": 0,
  "config": {
    "description": "A simple contact app.",
    "item_name": "Contact",
    "name": "Contacts"
  },
  "fields": [
    {
      "field_id": 1,
      "slug": "name",
      "external_id": "name",
      "label": "Name",
      "type": "text",
      "field_type": "single_text",
      "config": {
        "label": "Name",
        "slug": "name",
        "external_id": "name",
        "description": "The full name of the contact.",
        "show_description": true,
        "required": true,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": true,
        "settings": {
          "formatted": false,
          "format": "plain",
          "default_value": null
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

| Part of the app | In the copy |
| --- | --- |
| Type, description, record name, title settings, form settings and fields | Copied. The app and its fields get new IDs. Tape creates new slugs from the name of the app and the labels of the fields, so a field you renamed can have another slug in the copy |
| Position | In the same workspace, the copy goes after the last app. In another workspace, it keeps the `position` you send if no app there has it. Leave out `position` to put the copy last |
| Icons | Not copied. To set them, send `config.icon` as `icon` and `config.item_icon` as `item_icon` |
| Calculation fields | Refused with `400`. Add them afterwards |
| Blocks | Not copied. A new dashboard starts empty, and a new form holds only its submit button. To copy the blocks, read them with [Retrieve the blocks of an app](/docs/api/resource/block/retrieve-the-page-of-an-app) and send them as `children`. That page says what to leave out |
| Records | Not copied |

A form without a data source can't be copied this way, because a new form needs `data_source_app_id`.

**General behavior**

- Tape creates the fields in the order of the `fields` array.
- Each field takes the settings of its type, see [Fields](/docs/api/resource/field/overview). Default values in field settings apply to records created in the Tape app. Records created through the API or the Tape MCP Server don't get them.
- Set the record name with `item_name`. The response returns it as `record_name`.
- Without `position`, or with a `position` another app of the workspace has, the new app goes after the last app of the workspace.
- `children` are the first blocks of a new dashboard or form, created in the same atomic write as the app. Whoever may create the app may add its first blocks. Every other block check applies, including **Full access** to a form's data source when a field block creates a field there.
- `hide_name` defaults to `true` for a database app and `false` for a dashboard or form app. `hide_name_sidebar_navigation` defaults to `false`.
- `app_id`, `slug`, `root_block_id` and the other read-only keys of an app are ignored, so an app you read can be sent as it is. See [Copy an app](#copy-an-app).
- Calculation fields can't be created here. Leave them out and add them afterwards with [Update an app](#update-an-app). A request with a calculation field returns `400` with `validation`.

:::caution Workspace has 500 apps?
A workspace holds at most 500 apps. Further create requests then return an error. Delete an existing app to create a new one.
:::

**Requirements:** `apps:edit`, and a workspace role that may edit apps in the workspace. Works with a personal access token, an OAuth access token or a user API key.

**Query parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `reject_access_widening` | `boolean` | Default `false`. With `true`, Tape refuses the request with `400` (`dev_api_access_widening_rejected`) and applies nothing if it would let more people see or add data. That is a form's `submission_access_level` other than `no_access`, or a first report that ignores record permissions. It's a safeguard for a client that acts for a person, such as an AI agent. It is not a permission. The same token can send the request without it. |

**Body parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `workspace_id` | `integer` | Required. ID of the workspace to create the app in. |
| `name` | `string` | Required. Name of the app. |
| `item_name` | `string` | Name of one record, for example `Contact` (default: the app `name`). |
| `description` | `string` | Description of the app. |
| `position` | `number` | Position of the app in the workspace, the same `position` value apps return (default: after the last app of the workspace). |
| `fields` | `Array` | Fields to create with the app, in this order. See [Fields](/docs/api/resource/field/overview). |
| `icon` | `object` | Icon of the app. See [Icon](/docs/api/resource/icon). |
| `item_icon` | `object` | Icon of the records. See [Icon](/docs/api/resource/icon). |
| `type` | `string` | *Beta.* `database`, `dashboard` or `form` (default: `database`). |
| `form` | `object` | *Beta.* Required for a form app and refused for any other: `data_source_app_id` (required), `display_type`, `submission_access_level`, `dynamic_height`. See [Form settings](#form-settings). `null` is the same as leaving it out. |
| `children` | `Array` | *Beta.* The first blocks of a dashboard or form app. They can hold nested blocks up to the nesting limit. See [Limits](/docs/api/resource/block#limits). |
| `hide_name` | `boolean` | Hide the app's title while its workspace shows its apps as tabs (default: `true` for a database app, `false` otherwise). |
| `hide_name_sidebar_navigation` | `boolean` | Hide the app's title while its workspace lists its apps in the sidebar (default: `false`). |

<a id="update-app"></a>

## Update an app

Use this endpoint to rename an app, change its icons, or add, change and delete fields.

<EndpointBadge method="PUT" url="https://api.tapeapp.com/v1/app/{app_id}" />

The example updates the contacts app from [Create an app](#create-an-app). It deletes the "Name" field and adds two `single_text` fields, "First Name" and "Last Name". The "Notes" field is in neither `fields` nor `fields_to_delete`, so it stays unchanged.

<Tabs defaultValue="curl">

<TabItem value="curl" label="cURL">
<ContextCodeBlock language="shell" title='Request'>
{`curl -X PUT #BASE_URL/v1/app/1 \\
  -H "Authorization: Bearer $TAPE_TOKEN" \\
  -H "Content-Type: application/json" \\
  --data '{
    "fields": [
      {
        "field_type": "single_text",
        "config": {
          "label": "First Name",
          "description": "The first name of the contact.",
          "required": true
        }
      },
      {
        "field_type": "single_text",
        "config": {
          "label": "Last Name",
          "description": "The last name of the contact.",
          "required": true
        }
      }
    ],
    "fields_to_delete": [
      {
        "field_id": 10
      }
    ]
  }'
`}
</ContextCodeBlock>
</TabItem>

<TabItem value="json" label="JSON">

```json title="Request"
{
  "fields": [
    {
      "field_type": "single_text",
      "config": {
        "label": "First Name",
        "description": "The first name of the contact.",
        "required": true
      }
    },
    {
      "field_type": "single_text",
      "config": {
        "label": "Last Name",
        "description": "The last name of the contact.",
        "required": true
      }
    }
  ],
  "fields_to_delete": [
    {
      "field_id": 10
    }
  ]
}
```

</TabItem>
</Tabs>

```json title="Response"
{
  "app_id": 1,
  "workspace_id": 1,
  "workspace_name": "CRM",
  "slug": "contacts",
  "external_id": "contacts",
  "name": "Contacts",
  "record_name": "Contact",
  "item_name": "Contact",
  "type": "database",
  "description": "A simple contact app.",
  "position": 0,
  "config": {
    "description": "A simple contact app.",
    "item_name": "Contact",
    "name": "Contacts",
    "icon": {
      "type": "graphic",
      "id": "contacts"
    },
    "item_icon": {
      "type": "graphic",
      "id": "person"
    }
  },
  "fields": [
    {
      "field_id": 20,
      "external_id": "notes",
      "slug": "notes",
      "label": "Notes",
      "type": "text",
      "field_type": "multi_text",
      "config": {
        "label": "Notes",
        "slug": "notes",
        "external_id": "notes",
        "description": "Notes about the contact.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": true,
        "settings": {
          "formatted": true,
          "format": "html",
          "default_value": null
        }
      }
    },
    {
      "field_id": 30,
      "external_id": "first_name",
      "slug": "first_name",
      "label": "First Name",
      "type": "text",
      "field_type": "single_text",
      "config": {
        "label": "First Name",
        "slug": "first_name",
        "external_id": "first_name",
        "description": "The first name of the contact.",
        "show_description": true,
        "required": true,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": false,
        "settings": {
          "formatted": false,
          "format": "plain",
          "default_value": null
        }
      }
    },
    {
      "field_id": 40,
      "external_id": "last_name",
      "slug": "last_name",
      "label": "Last Name",
      "type": "text",
      "field_type": "single_text",
      "config": {
        "label": "Last Name",
        "slug": "last_name",
        "external_id": "last_name",
        "description": "The last name of the contact.",
        "show_description": true,
        "required": true,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": false,
        "settings": {
          "formatted": false,
          "format": "plain",
          "default_value": null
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

The response contains the updated app with all its fields.

To change how a form app is shown and what a person who submits it may see afterwards, send its [form settings](#form-settings):

```json title="Request"
{
  "form": {
    "display_type": "full_page",
    "submission_access_level": "can_view",
    "dynamic_height": true
  }
}
```

**General behavior**

- Send only the properties you want to change, with these exceptions. If you send `name` without `item_name`, the record name changes to the new app name too. An existing field you send in `fields` always needs `config.label`, and Tape resets `required`, `always_hidden`, `hidden_if_empty` and some settings of a date field when you leave them out. See [Create and update fields](/docs/api/resource/field/overview#create-and-update-fields).
- A field in `fields` with a `field_id` updates that existing field. A field without `field_id` creates a new field. Tape adds new fields after the existing ones, in the order of the array.
- To delete a field, add it to `fields_to_delete` with its `field_id`. This also deletes its values in every record. Entries copied from the app's `fields` property work too.
- Fields that are in neither array stay unchanged.
- To delete options of a category or status field, send `options_to_delete` in the `config.settings` of that field. See [Category](/docs/api/resource/field/category#app-update) and [Status](/docs/api/resource/field/status#app-update).
- Want to make sure a request never deletes a field or an option, and never rewrites the values records hold? Set `reject_deletions` to `true`. `reject_access_widening` doesn't stop these deletions.
- In `form`, omitted settings keep their value, and a setting sent with its current value changes nothing. `form: null` is the same as leaving it out.
- An omitted `hide_name` or `hide_name_sidebar_navigation` keeps its value.

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

<Link id="reject-deletions" />

With `reject_deletions=true`, these requests return `400` with `deletions_rejected`:

- a request that deletes a field (`fields_to_delete`) or an option (`options_to_delete`),
- a request that removes a custom label of an email, phone or link field, by leaving it out of `custom_labels`,
- a request that changes the `format` of a `multi_text` field, which would rewrite the field's value in every record.

Tape applies nothing from that request, not even the other changes in the body:

<ContextCodeBlock language="json">
{`{
  "status_code": 400,
  "endpoint": "/v1/app/1",
  "error_code": "deletions_rejected",
  "error_message": "This request asks for something to be deleted ('fields_to_delete' names 1 field(s)), and it was sent with 'reject_deletions=true'. Nothing was applied — not the deletions, and not the rest of the body. Remove the deletion from the request, or send it without 'reject_deletions'."
}`}
</ContextCodeBlock>

**Query parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `reject_deletions` | `boolean` | Reject the request with `400` (`deletions_rejected`) if it deletes a field (`fields_to_delete`) or an option (`options_to_delete`). The same happens if it removes a custom label of an email, phone or link field, or changes the `format` of a `multi_text` field. Nothing is applied then (default: `false`). |
| `reject_access_widening` | `boolean` | Default `false`. With `true`, Tape refuses the request with `400` (`dev_api_access_widening_rejected`) and applies nothing if it would let more people see or add data. That is a form's `submission_access_level` other than `no_access` that the request sets, or a new data source for an existing form, `null` included. It doesn't stop deleting fields or options. Use `reject_deletions` for that. It's a safeguard for a client that acts for a person, such as an AI agent. It is not a permission. The same token can send the request without it. |

**Body parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `name` | `string` | Name of the app. |
| `item_name` | `string` | Name of one record, for example `Contact`. |
| `description` | `string` | Description of the app. |
| `fields` | `Array` | Fields to create or update. A field with `field_id` is updated, a field without one is created. See [Fields](/docs/api/resource/field/overview). |
| `fields_to_delete` | `Array` | Fields to delete, each with its `field_id`. |
| `icon` | `object` | Icon of the app. See [Icon](/docs/api/resource/icon). |
| `item_icon` | `object` | Icon of the records. See [Icon](/docs/api/resource/icon). |
| `form` | `object` | *Beta.* The settings of a form app to change. See [Form settings](#form-settings). |
| `hide_name` | `boolean` | Hide the app's title while its workspace shows its apps as tabs. |
| `hide_name_sidebar_navigation` | `boolean` | Hide the app's title while its workspace lists its apps in the sidebar. |

## Update an app's field order

Use this endpoint to change the order of the fields in an app.

Tape adds a new field after the existing ones. After you add fields later, for example calculation fields, send all field IDs in the order you want.

<EndpointBadge method="PUT" url="https://api.tapeapp.com/v1/app/{app_id}/fields/order" />

The example moves the `notes` field (ID `20`) of the contacts app from the first to the last position.

<Tabs defaultValue="curl">

<TabItem value="curl" label="cURL">
<ContextCodeBlock language="shell" title='Request'>
{`curl -X PUT #BASE_URL/v1/app/1/fields/order \\
  -H "Authorization: Bearer $TAPE_TOKEN" \\
  -H "Content-Type: application/json" \\
  --data '{
    "fields": [
      {
        "field_id": 30
      },
      {
        "field_id": 40
      },
      {
        "field_id": 20
      }
    ]
  }'
`}
</ContextCodeBlock>
</TabItem>

<TabItem value="json" label="JSON">

```json title="Request"
{
  "fields": [
    {
      "field_id": 30
    },
    {
      "field_id": 40
    },
    {
      "field_id": 20
    }
  ]
}
```

</TabItem>
</Tabs>

```json title="Response"
{
  "app_id": 1,
  "workspace_id": 1,
  "workspace_name": "CRM",
  "slug": "contacts",
  "external_id": "contacts",
  "name": "Contacts",
  "record_name": "Contact",
  "item_name": "Contact",
  "type": "database",
  "description": "A simple contact app.",
  "position": 0,
  "config": {
    "description": "A simple contact app.",
    "item_name": "Contact",
    "name": "Contacts",
    "icon": {
      "type": "graphic",
      "id": "contacts"
    },
    "item_icon": {
      "type": "graphic",
      "id": "person"
    }
  },
  "fields": [
    {
      "field_id": 30,
      "external_id": "first_name",
      "slug": "first_name",
      "label": "First Name",
      "type": "text",
      "field_type": "single_text",
      "config": {
        "label": "First Name",
        "slug": "first_name",
        "external_id": "first_name",
        "description": "The first name of the contact.",
        "show_description": true,
        "required": true,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": false,
        "settings": {
          "formatted": false,
          "format": "plain",
          "default_value": null
        }
      }
    },
    {
      "field_id": 40,
      "external_id": "last_name",
      "slug": "last_name",
      "label": "Last Name",
      "type": "text",
      "field_type": "single_text",
      "config": {
        "label": "Last Name",
        "slug": "last_name",
        "external_id": "last_name",
        "description": "The last name of the contact.",
        "show_description": true,
        "required": true,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": false,
        "settings": {
          "formatted": false,
          "format": "plain",
          "default_value": null
        }
      }
    },
    {
      "field_id": 20,
      "external_id": "notes",
      "slug": "notes",
      "label": "Notes",
      "type": "text",
      "field_type": "multi_text",
      "config": {
        "label": "Notes",
        "slug": "notes",
        "external_id": "notes",
        "description": "Notes about the contact.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": true,
        "settings": {
          "formatted": true,
          "format": "html",
          "default_value": null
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

The response contains the app with its fields in the new order.

**General behavior**

- Identify each field by its `field_id`.
- To set the complete order, list all fields of the app.
- In an app where the new record experience is the default for everyone, set for the whole organization or for that app, the field order is the order of the field blocks in the desktop tree of its main [record layout](/docs/api/resource/record-layout). There, this endpoint swaps the places of the fields you name in that layout, so a request that names a single field changes nothing. Moving field blocks of the main layout with the [Block resource](/docs/api/resource/block) changes the field order too.
- In any other app, only this endpoint sets the field order.

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or a user API key.

**Body parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| `fields` | `Array` | Fields in the new order, each with its `field_id`. |

<a id="delete-app"></a>

## Delete an app

Use this endpoint to delete an app.

<EndpointBadge method="DELETE" url="https://api.tapeapp.com/v1/app/{app_id}" />

:::caution Can you undo deleting an app?
No. Deleting an app also deletes all its records and fields.
:::

<Tabs defaultValue="curl">

<TabItem value="curl" label="cURL">
<ContextCodeBlock language="shell" title='Request'>
{`curl -X DELETE #BASE_URL/v1/app/1 \\
  -H "Authorization: Bearer $TAPE_TOKEN"`}
</ContextCodeBlock>
</TabItem>

</Tabs>

```json title="Response"
{
  "app_id": 1
}
```

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or a user API key.

## Next steps

- [Workspace](/docs/api/resource/workspace#retrieve-workspaces): find the `workspace_id` to create an app in.
- [Field](/docs/api/resource/field/overview): the format of every field type in an app.
- [Record](/docs/api/resource/record): create and read the records of a database app.
- [View](/docs/api/resource/view): read and change the views of an app.
- [Block](/docs/api/resource/block): build dashboards and forms block by block (beta).
- [Record layout](/docs/api/resource/record-layout): arrange how the records of a database app open (beta).
- [Icon](/docs/api/resource/icon): set the icons of an app, its records and its fields.
- [Webhook](/docs/api/resource/webhook): get notified when an app or its records change.
- [Capabilities](/docs/api/capabilities): what `apps:read` and `apps:edit` allow.
