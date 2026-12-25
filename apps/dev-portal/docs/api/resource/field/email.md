---
id: email
title: Email field
sidebar_label: Email
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';

Use an email field to store one or more email addresses in a record.

Tape has one email field type. `multi_email` is the **Email** field. It holds one or more email addresses, each with a type label such as `work` or `home`.

An email field has the [common field properties](/docs/api/resource/field/overview#common-properties) and its own `settings`. To read and write the email addresses of a record, see [Email field value](/docs/api/resource/field-value/email).

```json title="Email field object"
{
  "field_id": 2,
  "external_id": "email",
  "slug": "email",
  "label": "Email",
  "type": "email",
  "field_type": "multi_email",
  "config": {
    "label": "Email",
    "slug": "email",
    "external_id": "email",
    "description": "The email addresses of the contact.",
    "show_description": true,
    "required": false,
    "always_hidden": false,
    "hidden_if_empty": false,
    "primary": false,
    "settings": {
      "only_allow_single_entry": false,
      "label_setting": "default",
      "custom_labels": [
        { "id": "3f6c1e2a-8b4d-4f1e-9a7c-2d5e8b1f0c34", "label": "Billing" }
      ],
      "default_value": { "type": "work", "value": null }
    }
  }
}
```

| Property | Type | Description | Example value |
| :-- | :-- | :-- | :-- |
| `type` | `string` | `"email"` for an email field. | `"email"` |
| `field_type` | `string` | `"multi_email"`. | `"multi_email"` |
| `config.settings.only_allow_single_entry` | `boolean` | If `true`, users can add only one email address in Tape. The API still accepts more than one. Default: `false`. | `false` |
| `config.settings.label_setting` | `string` | Which type labels the field offers: `"default"` (`home`, `work`, `other`, plus the field's own labels), `"custom_only"` (only the field's own labels) or `"none"`. With `"none"`, Tape ignores a `type` you send with a field value. Email addresses added before keep their label until you send them again in an update. Default: `"default"`. | `"default"` |
| `config.settings.custom_labels` | `array` | The field's own labels, in the order Tape offers them, `[]` for none. See [Custom labels](#custom-labels). | `[{ "id": "3f6c...", "label": "Billing" }]` |
| `config.settings.default_value` | `object` | What a new email entry starts with in the Tape app, or `null`. `type` is a built-in label or the text of a custom label, `value` is an email address. Both are `null` when not set. See [Default values](/docs/api/resource/field/overview#default-values). | `{ "type": "work", "value": null }` |

### Custom labels

Each custom label has an `id` and a non-empty `label`. A field can hold a limited number of custom labels, and two labels of a field can't have the same text, ignoring case.

- Sending `custom_labels` replaces the field's labels as a whole. A label with an `id` stays and takes the text and position you send. A label without `id` is new. A label of the field that isn't in the list is removed. `[]` removes all labels. Email addresses that carry a removed label stay in their records without a label, and the API returns them with `"type": "work"`.
- Renaming a label renames it in every record entry that carries it.
- When you create a field, Tape gives every label a new ID and ignores an `id` you send. So you can send the labels of a field you read to create a new field.
- In record requests and in `default_value`, name a custom label by its text.

## App creation

Use the [create app endpoint](/docs/api/resource/app#create-an-app) to create email fields together with a new app.

<EndpointBadge method="POST" url="https://api.tapeapp.com/v1/app" />

The example creates a contacts app in the workspace with ID `1`. The app gets a `single_text` field "Name" and a `multi_email` field "Email" with the custom label "Billing". A new email entry starts with the label `work`.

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
        "field_type": "multi_email",
        "config": {
          "label": "Email",
          "description": "The email addresses of the contact.",
          "required": false,
          "settings": {
            "only_allow_single_entry": false,
            "custom_labels": [{ "label": "Billing" }],
            "default_value": { "type": "work" }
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
      "field_type": "multi_email",
      "config": {
        "label": "Email",
        "description": "The email addresses of the contact.",
        "required": false,
        "settings": {
          "only_allow_single_entry": false,
          "custom_labels": [{ "label": "Billing" }],
          "default_value": { "type": "work" }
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
      "external_id": "email",
      "slug": "email",
      "label": "Email",
      "type": "email",
      "field_type": "multi_email",
      "config": {
        "label": "Email",
        "slug": "email",
        "external_id": "email",
        "description": "The email addresses of the contact.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": false,
        "settings": {
          "only_allow_single_entry": false,
          "label_setting": "default",
          "custom_labels": [
            { "id": "3f6c1e2a-8b4d-4f1e-9a7c-2d5e8b1f0c34", "label": "Billing" }
          ],
          "default_value": { "type": "work", "value": null }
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

- Without `only_allow_single_entry`, it's `false`. Without `label_setting`, a new email field offers the built-in labels (`"default"`).
- `default_value.type` can name a custom label sent in the same request.
- `default_value` applies to records created in the Tape app. Records you create through the API don't get it.
- Without `primary`, Tape makes the first field of the request the primary field. Here, that's "Name".
- A new field with a `description` shows it as help text (`show_description` is `true`). Send `"show_description": false` to hide it.

**Requirements:** `apps:edit`, and a workspace role that may edit apps in the workspace. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

- A `label_setting` other than `"default"`, `"custom_only"` or `"none"` returns `400`.
- An empty custom label, a label that is too long, two labels with the same text, or too many labels returns `400`.
- A `default_value.type` that is neither a built-in label nor a label of the field returns `400`.

## App update

Use the [update app endpoint](/docs/api/resource/app#update-an-app) to create new email fields in an app or to change existing ones.

<EndpointBadge method="PUT" url="https://api.tapeapp.com/v1/app/{appId}" />

The example changes the "Email" field (ID `2`) of the contacts app so that users can add only one email address in Tape. It keeps the label "Billing" and adds the label "Support".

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
        "field_id": 2,
        "config": {
          "label": "Email",
          "description": "The email address of the contact.",
          "required": false,
          "settings": {
            "only_allow_single_entry": true,
            "custom_labels": [
              { "id": "3f6c1e2a-8b4d-4f1e-9a7c-2d5e8b1f0c34", "label": "Billing" },
              { "label": "Support" }
            ]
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
  "fields": [
    {
      "field_id": 2,
      "config": {
        "label": "Email",
        "description": "The email address of the contact.",
        "required": false,
        "settings": {
          "only_allow_single_entry": true,
          "custom_labels": [
            { "id": "3f6c1e2a-8b4d-4f1e-9a7c-2d5e8b1f0c34", "label": "Billing" },
            { "label": "Support" }
          ]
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
      "external_id": "email",
      "slug": "email",
      "label": "Email",
      "type": "email",
      "field_type": "multi_email",
      "config": {
        "label": "Email",
        "slug": "email",
        "external_id": "email",
        "description": "The email address of the contact.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": false,
        "settings": {
          "only_allow_single_entry": true,
          "label_setting": "default",
          "custom_labels": [
            { "id": "3f6c1e2a-8b4d-4f1e-9a7c-2d5e8b1f0c34", "label": "Billing" },
            { "id": "9b2d7f40-1c6e-4a3b-8f5d-6e0a2c4b7d19", "label": "Support" }
          ],
          "default_value": { "type": "work", "value": null }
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

- A field with `field_id` updates that field. A field without `field_id` creates a new field and needs a `field_type`.
- Settings you leave out stay as they are. Here, `label_setting` and `default_value` stay.
- `only_allow_single_entry` changes only what users can do in Tape. Email addresses that a record already has stay.
- `custom_labels` replaces the field's labels. Send every label you keep with its `id`. See [Custom labels](#custom-labels).
- Send `required`, `always_hidden` and `hidden_if_empty` with every field you update. Tape sets left-out switches to `false`. Without `description` and `show_description`, the help text stays as it is. See [Create and update fields](/docs/api/resource/field/overview#create-and-update-fields).
- Fields that aren't in the request stay unchanged.

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

- Every field you update needs `config.label`, even if the label stays the same. Without it, Tape rejects the request with `400` and `input_validation`. The message reads, for example, `Invalid input: data/fields/0/config must have required property 'label'`.
- A custom label `id` that doesn't belong to the field returns `400`.
- With `reject_deletions=true`, a `custom_labels` list that leaves out a label of the field returns `400` with `deletions_rejected`. Tape applies nothing from the request.

## Next steps

- [Email field value](/docs/api/resource/field-value/email): read and write the email addresses of a record.
- [Field](/docs/api/resource/field/overview): the properties all field types share.
- [App](/docs/api/resource/app): create, update and delete apps with their fields.
- [Capabilities](/docs/api/capabilities): what `apps:edit` allows.
