---
id: image
title: Image field
sidebar_label: Image
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';

Use an image field to store photos and other images in a record.

Tape has one image field type. `multi_image` is the **Image** field. It holds one or more images.

An image field has the [common field properties](/docs/api/resource/field/overview#common-properties) and the `settings` below. To read and write the images of a record, see [Image field value](/docs/api/resource/field-value/image).

```json title="Image field object"
{
  "field_id": 1,
  "external_id": "photos",
  "slug": "photos",
  "label": "Photos",
  "type": "file",
  "field_type": "multi_image",
  "config": {
    "label": "Photos",
    "slug": "photos",
    "external_id": "photos",
    "description": "Photos of the property.",
    "show_description": true,
    "required": false,
    "always_hidden": false,
    "hidden_if_empty": false,
    "primary": false,
    "settings": {
      "multiple": true,
      "only_allow_single_entry": false,
      "layout": "large"
    }
  }
}
```

| Property | Type | Description | Example value |
| :-- | :-- | :-- | :-- |
| `type` | `string` | `"file"` for the image field. | `"file"` |
| `field_type` | `string` | `"multi_image"`. | `"multi_image"` |
| `config.settings.multiple` (read-only) | `boolean` | Whether the field holds several images. `false` when `only_allow_single_entry` is `true`. | `true` |
| `config.settings.only_allow_single_entry` | `boolean` | Whether the Tape app lets the field hold only one image. Record requests through the API aren't checked, see [Rules the Tape app enforces](/docs/api/resource/field/overview#rules-the-tape-app-enforces). Default: `false`. | `false` |
| `config.settings.layout` | `string` | How large Tape shows the images in a record: `"small"`, `"medium"` (default) or `"large"`. | `"large"` |

## App creation

Use the [create app endpoint](/docs/api/resource/app#create-an-app) to create image fields together with a new app.

<EndpointBadge method="POST" url="https://api.tapeapp.com/v1/app" />

The example creates a properties app in the workspace with ID `1`. The app gets a `multi_image` field "Photos" with large images. The example leaves out other fields of a properties app, like "Name", "Address" or "Price".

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
    "name": "Properties",
    "item_name": "Property",
    "fields": [
      {
        "field_type": "multi_image",
        "config": {
          "label": "Photos",
          "description": "Photos of the property.",
          "required": false,
          "settings": {
            "layout": "large"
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
  "name": "Properties",
  "item_name": "Property",
  "fields": [
    {
      "field_type": "multi_image",
      "config": {
        "label": "Photos",
        "description": "Photos of the property.",
        "required": false,
        "settings": {
          "layout": "large"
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
  "workspace_name": "Real estate",
  "slug": "properties",
  "external_id": "properties",
  "name": "Properties",
  "record_name": "Property",
  "item_name": "Property",
  "type": "database",
  "position": 0,
  "config": {
    "item_name": "Property",
    "name": "Properties"
  },
  "fields": [
    {
      "field_id": 1,
      "external_id": "photos",
      "slug": "photos",
      "label": "Photos",
      "type": "file",
      "field_type": "multi_image",
      "config": {
        "label": "Photos",
        "slug": "photos",
        "external_id": "photos",
        "description": "Photos of the property.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": true,
        "settings": {
          "multiple": true,
          "only_allow_single_entry": false,
          "layout": "large"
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

- Without `layout`, a new field shows medium-sized images. Without `only_allow_single_entry`, it holds several images.
- Without `primary`, Tape makes the first field of the request the primary field. Here, that's "Photos".
- A new field with a `description` shows it as help text (`show_description` is `true`). Send `"show_description": false` to hide it.

**Requirements:** `apps:edit`, and a workspace role that may edit apps in the workspace. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

- A `layout` other than `"small"`, `"medium"` or `"large"` returns `400`.

## App update

Use the [update app endpoint](/docs/api/resource/app#update-an-app) to create new image fields in an app or to change existing ones.

<EndpointBadge method="PUT" url="https://api.tapeapp.com/v1/app/{appId}" />

The example changes the description of the "Photos" field (ID `1`) of the properties app and limits it to one image in Tape.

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
          "label": "Photos",
          "description": "The main photo of the property.",
          "required": false,
          "settings": {
            "only_allow_single_entry": true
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
      "field_id": 1,
      "config": {
        "label": "Photos",
        "description": "The main photo of the property.",
        "required": false,
        "settings": {
          "only_allow_single_entry": true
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
  "workspace_name": "Real estate",
  "slug": "properties",
  "external_id": "properties",
  "name": "Properties",
  "record_name": "Property",
  "item_name": "Property",
  "type": "database",
  "position": 0,
  "config": {
    "item_name": "Property",
    "name": "Properties"
  },
  "fields": [
    {
      "field_id": 1,
      "external_id": "photos",
      "slug": "photos",
      "label": "Photos",
      "type": "file",
      "field_type": "multi_image",
      "config": {
        "label": "Photos",
        "slug": "photos",
        "external_id": "photos",
        "description": "The main photo of the property.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": true,
        "settings": {
          "multiple": false,
          "only_allow_single_entry": true,
          "layout": "large"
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
- Settings you leave out stay as they are. Here, `layout` stays `"large"`.
- A field limited to one entry returns `"multiple": false`. `only_allow_single_entry` changes only what users can do in Tape. Images that a record already holds stay.
- Send `required`, `always_hidden` and `hidden_if_empty` with every field you update. Tape sets left-out switches to `false`. Without `description` and `show_description`, the help text stays as it is. See [Create and update fields](/docs/api/resource/field/overview#create-and-update-fields).
- Fields that aren't in the request stay unchanged.

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

- Every field you update needs `config.label`, even if the label stays the same. Without it, Tape rejects the request with `400` and `input_validation`. The message reads, for example, `Invalid input: data/fields/0/config must have required property 'label'`.
- A `layout` other than `"small"`, `"medium"` or `"large"` returns `400`.

## Next steps

- [Image field value](/docs/api/resource/field-value/image): read and write the images of a record.
- [File](/docs/api/resource/file): upload images before you add them to a record.
- [Attachment field](/docs/api/resource/field/attachment): a field that holds files of any type.
- [Field](/docs/api/resource/field/overview): the properties all field types share.
- [App](/docs/api/resource/app): create, update and delete apps with their fields.
- [Capabilities](/docs/api/capabilities): what `apps:edit` allows.
