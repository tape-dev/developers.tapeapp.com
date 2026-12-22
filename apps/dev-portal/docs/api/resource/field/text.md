---
id: text
title: Text field
sidebar_label: Text
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';

Use a text field to store a name, a note or any other text in a record.

Tape has two text field types:

- `single_text` is the **Single line text** field. It holds plain text with up to 500 characters.
- `multi_text` is the **Multi line text** field. It holds rich text (HTML) with up to 150000 characters, or plain text, which can be longer.

A text field has the [common field properties](/docs/api/resource/field/overview#common-properties) and the `settings` below. To read and write the text of a record, see [Text field value](/docs/api/resource/field-value/text).

```json title="Text field object"
{
  "field_id": 2,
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
      "default_value": "Met at: "
    }
  }
}
```

| Property | Type | Description | Example value |
| :-- | :-- | :-- | :-- |
| `type` | `string` | `"text"` for both text field types. | `"text"` |
| `field_type` | `string` | `"single_text"` or `"multi_text"`. | `"multi_text"` |
| `config.settings.formatted` (read-only) | `boolean` | `false` for `single_text`, `true` for `multi_text`. | `true` |
| `config.settings.format` | `string` | Text format of the field. `"plain"` for every `single_text` field. For `multi_text`, `"html"` (rich text, the default) or `"plain"`. Fields that still use the retired code format return `"code"`. See [Text format](#text-format). | `"html"` |
| `config.settings.default_value` | `string` | The text a record created in the Tape app starts with, or `null`. Plain text, also for a `multi_text` field with `"format": "html"`. A `single_text` default holds up to 500 characters, a `multi_text` default up to 150000 characters. `null` or `""` removes it. See [Default values](/docs/api/resource/field/overview#default-values). | `"Met at: "` |

### Text format

You can set `format` when you create a `multi_text` field, and change it later in an update.

Changing the format converts the values that the records already hold, shortly after Tape saves the update. Switching to `"plain"` removes their formatting, which you can't undo. Switching to `"html"` shortens values longer than 150000 characters. An update sent with `reject_deletions=true` that changes the format returns `400` with `deletions_rejected`, see [Update an app](/docs/api/resource/app#update-an-app).

## App creation

Use the [create app endpoint](/docs/api/resource/app#create-an-app) to create text fields together with a new app.

<EndpointBadge method="POST" url="https://api.tapeapp.com/v1/app" />

The example creates a contacts app in the workspace with ID `1`. The app gets a `single_text` field "Name" and a `multi_text` field "Notes" with rich text and a default text.

Find the workspace ID with [Retrieve workspaces](/docs/api/resource/workspace#retrieve-workspaces).

<Tabs defaultValue="curl">

<TabItem value="curl" label="cURL">
<ContextCodeBlock language="shell" title='Request'>
{`
curl -X POST #BASE_URL/v1/app/ \\
  -H "Authorization: Bearer $TAPE_TOKEN" \\
  -H "Content-Type: application/json" \\
  --data '{
    "workspace_id": 1,
    "name": "Contacts",
    "item_name": "Contact",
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
          "required": false,
          "settings": {
            "format": "html",
            "default_value": "Met at: "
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
  "workspace_id": 1,
  "name": "Contacts",
  "item_name": "Contact",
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
        "required": false,
        "settings": {
          "format": "html",
          "default_value": "Met at: "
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
  "app_id": 1,
  "workspace_id": 1,
  "workspace_name": "Sales",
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
  },
  "fields": [
    {
      "field_id": 1,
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
      "field_id": 2,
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
          "default_value": "Met at: "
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

**General behavior**

- Without `primary`, Tape makes the first field of the request the primary field. Here, that's "Name".
- Without `format`, a new `multi_text` field uses rich text (`"format": "html"`).
- A new field with a `description` shows it as help text (`show_description` is `true`). Send `"show_description": false` to hide it.
- The default text applies to records created in the Tape app. Records you create through the API don't get it.

**Requirements:** `apps:edit`, and a workspace role that may edit apps in the workspace. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

- A `format` other than `"html"` or `"plain"` returns `400`. You can't create a field with `"code"`.
- A `default_value` longer than 500 characters on `single_text`, or longer than 150000 characters on `multi_text`, returns `400`.

## App update

Use the [update app endpoint](/docs/api/resource/app#update-an-app) to create new text fields in an app or to change existing ones.

<EndpointBadge method="PUT" url="https://api.tapeapp.com/v1/app/{appId}" />

The example splits the "Name" field of the contacts app into "First Name" and "Last Name". It renames the field with ID `1` to "First Name" and creates a new `single_text` field "Last Name". The "Notes" field isn't in the request, so it stays unchanged.

Find the app ID and the field IDs in the [Developer view of the app](/docs/api/resource/app#find-app-and-field-ids).

<Tabs defaultValue="curl">

<TabItem value="curl" label="cURL">
<ContextCodeBlock language="shell" title='Request'>
{`
curl -X PUT #BASE_URL/v1/app/1 \\
  -H "Authorization: Bearer $TAPE_TOKEN" \\
  -H "Content-Type: application/json" \\
  --data '{
    "fields": [
      {
        "field_id": 1,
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
      "field_id": 1,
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
  ]
}
```

</TabItem>
</Tabs>

```json title="Response"
{
  "app_id": 1,
  "workspace_id": 1,
  "workspace_name": "Sales",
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
  },
  "fields": [
    {
      "field_id": 1,
      "external_id": "name",
      "slug": "name",
      "label": "First Name",
      "type": "text",
      "field_type": "single_text",
      "config": {
        "label": "First Name",
        "slug": "name",
        "external_id": "name",
        "description": "The first name of the contact.",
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
      "field_id": 2,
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
          "default_value": "Met at: "
        }
      }
    },
    {
      "field_id": 3,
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

**General behavior**

- A field with `field_id` updates that field. A field without `field_id` creates a new field and needs a `field_type`. Tape adds new fields after the existing ones.
- Renaming a field keeps its `slug`. The renamed field "First Name" still has the slug `name`.
- Settings you leave out keep their values. Send `"default_value": null` to remove a default text.
- Sending the current `format` of a `multi_text` field, or leaving `format` out, changes nothing. A field that still uses `"code"` accepts `"code"` and keeps it.
- Send `required`, `always_hidden` and `hidden_if_empty` with every field you update. Tape sets left-out switches to `false`. Without `description` and `show_description`, the help text stays as it is. See [Create and update fields](/docs/api/resource/field/overview#create-and-update-fields).
- Fields that aren't in the request stay unchanged.

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

- Every field you update needs `config.label`, even if the label stays the same. Without it, Tape rejects the request with `400` and `input_validation`. The message reads, for example, `Invalid input: data/fields/0/config must have required property 'label'`.
- `"format": "code"` on a field that doesn't use the code format returns `400`.
- A format change sent with `reject_deletions=true` returns `400` with `deletions_rejected`. Tape applies nothing from the request.

## Next steps

- [Text field value](/docs/api/resource/field-value/text): read and write the text of a record.
- [Field](/docs/api/resource/field/overview): the properties all field types share.
- [App](/docs/api/resource/app): create, update and delete apps with their fields.
- [Capabilities](/docs/api/capabilities): what `apps:edit` allows.
