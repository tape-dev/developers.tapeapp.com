---
id: link
title: Link field
sidebar_label: Link
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';

Use a link field to store one or more web addresses in a record, such as a company website or social profiles.

Tape has one link field type. `multi_link` is the **Link** field. It holds one or more links. Tape adds a preview with title and description to each link.

A link field has the [common field properties](/docs/api/resource/field/overview#common-properties) and its own `settings`. To read and write the links of a record, see [Link field value](/docs/api/resource/field-value/link).

```json title="Link field object"
{
  "field_id": 2,
  "external_id": "website",
  "slug": "website",
  "label": "Website",
  "type": "embed",
  "field_type": "multi_link",
  "config": {
    "label": "Website",
    "slug": "website",
    "external_id": "website",
    "description": "The website and social profiles of the company.",
    "show_description": true,
    "required": false,
    "always_hidden": false,
    "hidden_if_empty": false,
    "primary": false,
    "settings": {
      "only_allow_single_entry": false,
      "show_full_url": false,
      "label_setting": "default",
      "custom_labels": [],
      "default_value": null
    }
  }
}
```

| Property | Type | Description | Example value |
| :-- | :-- | :-- | :-- |
| `type` | `string` | `"embed"` for a link field. | `"embed"` |
| `field_type` | `string` | `"multi_link"`. | `"multi_link"` |
| `config.settings.only_allow_single_entry` | `boolean` | Whether the Tape app lets the field hold only one link. The API still accepts more than one. Default: `false`. | `false` |
| `config.settings.show_full_url` | `boolean` | Whether Tape shows the full web address of a link instead of a shortened one. Default: `false`. | `false` |
| `config.settings.label_setting` | `string` | Which type labels the field offers: `"default"` (all built-in labels, plus the field's own labels), `"url"` (`homepage`, `work`, `home`, `other`), `"social_profile"` (`linkedin`, `x`, `instagram`, `facebook`, `youtube`, `tiktok`, `threads`, `reddit`, `bluesky`, `other`), `"custom_only"` (only the field's own labels) or `"none"`. `"url"` and `"social_profile"` also offer the field's own labels. With `"none"`, Tape ignores a `type` you send with a field value. Default: `"default"`. | `"default"` |
| `config.settings.custom_labels` | `array` | The field's own labels, in the order Tape offers them, `[]` for none. They work as on an [email field](/docs/api/resource/field/email#custom-labels), but a link with a removed label returns `"link_type": null`. | `[]` |
| `config.settings.default_value` | `object` | What a new link entry starts with in the Tape app, or `null`. `type` is a built-in label or the text of a custom label, `value` is a web address. Tape adds `https://` to an address without a scheme. Both are `null` when not set. See [Default values](/docs/api/resource/field/overview#default-values). | `{ "type": "linkedin", "value": null }` |

## App creation

Use the [create app endpoint](/docs/api/resource/app#create-an-app) to create link fields together with a new app.

<EndpointBadge method="POST" url="https://api.tapeapp.com/v1/app" />

The example creates a companies app in the workspace with ID `1`. The app gets a `single_text` field "Name" and a `multi_link` field "Website" with the default labels.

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
    "name": "Companies",
    "item_name": "Company",
    "fields": [
      {
        "field_type": "single_text",
        "config": {
          "label": "Name",
          "description": "The name of the company.",
          "required": true
        }
      },
      {
        "field_type": "multi_link",
        "config": {
          "label": "Website",
          "description": "The website and social profiles of the company.",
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
  "name": "Companies",
  "item_name": "Company",
  "fields": [
    {
      "field_type": "single_text",
      "config": {
        "label": "Name",
        "description": "The name of the company.",
        "required": true
      }
    },
    {
      "field_type": "multi_link",
      "config": {
        "label": "Website",
        "description": "The website and social profiles of the company.",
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
  "slug": "companies",
  "external_id": "companies",
  "name": "Companies",
  "record_name": "Company",
  "item_name": "Company",
  "type": "database",
  "position": 0,
  "config": {
    "item_name": "Company",
    "name": "Companies"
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
        "description": "The name of the company.",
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
      "external_id": "website",
      "slug": "website",
      "label": "Website",
      "type": "embed",
      "field_type": "multi_link",
      "config": {
        "label": "Website",
        "slug": "website",
        "external_id": "website",
        "description": "The website and social profiles of the company.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": false,
        "settings": {
          "only_allow_single_entry": false,
          "show_full_url": false,
          "label_setting": "default",
          "custom_labels": [],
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

- Without `settings`, a new link field holds several links, shows shortened addresses and offers all built-in labels (`"label_setting": "default"`).
- `default_value` applies to records created in the Tape app. Records you create through the API don't get it.
- Without `primary`, Tape makes the first field of the request the primary field. Here, that's "Name".
- A new field with a `description` shows it as help text (`show_description` is `true`). Send `"show_description": false` to hide it.

**Requirements:** `apps:edit`, and a workspace role that may edit apps in the workspace. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

- A `label_setting` other than `"default"`, `"url"`, `"social_profile"`, `"custom_only"` or `"none"` returns `400`.
- An empty custom label, a label that is too long, two labels with the same text, or too many labels returns `400`.
- A `default_value.type` that is neither a built-in label nor a label of the field, or a `default_value.value` that isn't a web address, returns `400`.

## App update

Use the [update app endpoint](/docs/api/resource/app#update-an-app) to create new link fields in an app or to change existing ones.

<EndpointBadge method="PUT" url="https://api.tapeapp.com/v1/app/{appId}" />

The example renames the "Website" field (ID `2`) of the companies app to "Web profiles". It offers only the social profile labels, shows full web addresses, and a new link entry starts with the label `linkedin`.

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
          "label": "Web profiles",
          "description": "The website and social profiles of the company.",
          "required": false,
          "settings": {
            "label_setting": "social_profile",
            "show_full_url": true,
            "default_value": { "type": "linkedin" }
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
        "label": "Web profiles",
        "description": "The website and social profiles of the company.",
        "required": false,
        "settings": {
          "label_setting": "social_profile",
          "show_full_url": true,
          "default_value": { "type": "linkedin" }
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
  "slug": "companies",
  "external_id": "companies",
  "name": "Companies",
  "record_name": "Company",
  "item_name": "Company",
  "type": "database",
  "position": 0,
  "config": {
    "item_name": "Company",
    "name": "Companies"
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
        "description": "The name of the company.",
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
      "external_id": "website",
      "slug": "website",
      "label": "Web profiles",
      "type": "embed",
      "field_type": "multi_link",
      "config": {
        "label": "Web profiles",
        "slug": "website",
        "external_id": "website",
        "description": "The website and social profiles of the company.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": false,
        "settings": {
          "only_allow_single_entry": false,
          "show_full_url": true,
          "label_setting": "social_profile",
          "custom_labels": [],
          "default_value": { "type": "linkedin", "value": null }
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
- Renaming a field keeps its `slug`. The renamed field "Web profiles" still has the slug `website`.
- Settings you leave out stay as they are. Send `"default_value": null` to remove a default value.
- `custom_labels` replaces the field's labels. Send every label you keep with its `id`. See [Custom labels](/docs/api/resource/field/email#custom-labels).
- Send `required`, `always_hidden` and `hidden_if_empty` with every field you update. Tape sets left-out switches to `false`. Without `description` and `show_description`, the help text stays as it is. See [Create and update fields](/docs/api/resource/field/overview#create-and-update-fields).
- Fields that aren't in the request stay unchanged.

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

- Every field you update needs `config.label`, even if the label stays the same. Without it, Tape rejects the request with `400` and `input_validation`. The message reads, for example, `Invalid input: data/fields/0/config must have required property 'label'`.
- A custom label `id` that doesn't belong to the field returns `400`.
- With `reject_deletions=true`, a `custom_labels` list that leaves out a label of the field returns `400` with `deletions_rejected`. Tape applies nothing from the request.

## Next steps

- [Link field value](/docs/api/resource/field-value/link): read and write the links of a record.
- [Field](/docs/api/resource/field/overview): the properties all field types share.
- [App](/docs/api/resource/app): create, update and delete apps with their fields.
- [Capabilities](/docs/api/capabilities): what `apps:edit` allows.
