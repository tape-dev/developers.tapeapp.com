---
id: location
title: Location field
sidebar_label: Location
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';

Use a location field to store an address in a record, such as the address of a property or a solar site.

Tape has one location field type. `single_location` is the **Location** field. It holds one address with its parts and, if you add them, its coordinates.

A location field has the [common field properties](/docs/api/resource/field/overview#common-properties) and its own `settings`. To read and write the address of a record, see [Location field value](/docs/api/resource/field-value/location).

```json title="Location field object"
{
  "field_id": 2,
  "external_id": "address",
  "slug": "address",
  "label": "Address",
  "type": "location",
  "field_type": "single_location",
  "config": {
    "label": "Address",
    "slug": "address",
    "external_id": "address",
    "description": "The address of the property.",
    "show_description": true,
    "required": false,
    "always_hidden": false,
    "hidden_if_empty": false,
    "primary": false,
    "settings": {
      "has_map": true,
      "default_value": { "type": "current_location" }
    }
  }
}
```

| Property | Type | Description | Example value |
| :-- | :-- | :-- | :-- |
| `type` | `string` | `"location"` for a location field. | `"location"` |
| `field_type` | `string` | `"single_location"`. | `"single_location"` |
| `config.settings.has_map` | `boolean` | If `true`, Tape shows a map with the address in the record. The field block of a record layout can set this itself with `location_show_map`, which wins over `has_map`. Default: `false`. | `true` |
| `config.settings.default_value` | `object` | The location a record created in the Tape app starts with, or `null`. See [Location default value](#location-default-value). | `{ "type": "current_location" }` |

The map needs coordinates. Tape doesn't look them up for an address from the API. Send `latitude` and `longitude` with the [field value](/docs/api/resource/field-value/location#record-creation).

### Location default value

`default_value` is `null` or one of these objects:

| `type` | Properties | Meaning |
| :-- | :-- | :-- |
| `"current_location"` | none | The location of the user who creates the record, if their device shares it. |
| `"exact"` | `value`, `street_address`, `postal_code`, `city`, `state`, `country`, `name`, `latitude`, `longitude` | A fixed location. Send at least one property besides `type`. Each address property holds a short text. `name` is the name of the place, for example a building. `latitude` is between -90 and 90, `longitude` between -180 and 180. |

In a response, `value` of an `exact` default is the full address in one line. In a request, Tape uses `value` as the street address only if you send no other address property. So you can send a default you read back unchanged.

`default_value` applies to records created in the Tape app. Records you create through the API don't get it.

## App creation

Use the [create app endpoint](/docs/api/resource/app#create-an-app) to create location fields together with a new app.

<EndpointBadge method="POST" url="https://api.tapeapp.com/v1/app" />

The example creates a properties app in the workspace with ID `1`. The app gets a `single_text` field "Name" and a `single_location` field "Address" with a map. A property created in Tape starts with the current location of its creator.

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
        "field_type": "single_text",
        "config": {
          "label": "Name",
          "description": "The name of the property.",
          "required": true
        }
      },
      {
        "field_type": "single_location",
        "config": {
          "label": "Address",
          "description": "The address of the property.",
          "required": false,
          "settings": {
            "has_map": true,
            "default_value": { "type": "current_location" }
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
      "field_type": "single_text",
      "config": {
        "label": "Name",
        "description": "The name of the property.",
        "required": true
      }
    },
    {
      "field_type": "single_location",
      "config": {
        "label": "Address",
        "description": "The address of the property.",
        "required": false,
        "settings": {
          "has_map": true,
          "default_value": { "type": "current_location" }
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
      "external_id": "name",
      "slug": "name",
      "label": "Name",
      "type": "text",
      "field_type": "single_text",
      "config": {
        "label": "Name",
        "slug": "name",
        "external_id": "name",
        "description": "The name of the property.",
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
      "external_id": "address",
      "slug": "address",
      "label": "Address",
      "type": "location",
      "field_type": "single_location",
      "config": {
        "label": "Address",
        "slug": "address",
        "external_id": "address",
        "description": "The address of the property.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": false,
        "settings": {
          "has_map": true,
          "default_value": { "type": "current_location" }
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

- Without `has_map`, the field shows no map. Without `default_value`, it has no default location.
- Without `primary`, Tape makes the first field of the request the primary field. Here, that's "Name".
- A new field with a `description` shows it as help text (`show_description` is `true`). Send `"show_description": false` to hide it.

**Requirements:** `apps:edit`, and a workspace role that may edit apps in the workspace. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

- A `default_value` with an unknown `type`, an `exact` default without any property besides `type`, an address property that is too long, or coordinates out of range returns `400`.

## App update

Use the [update app endpoint](/docs/api/resource/app#update-an-app) to create new location fields in an app or to change existing ones.

<EndpointBadge method="PUT" url="https://api.tapeapp.com/v1/app/{appId}" />

The example turns off the map of the "Address" field (ID `2`) of the properties app.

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
          "label": "Address",
          "description": "The address of the property.",
          "required": false,
          "settings": {
            "has_map": false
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
        "label": "Address",
        "description": "The address of the property.",
        "required": false,
        "settings": {
          "has_map": false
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
      "external_id": "name",
      "slug": "name",
      "label": "Name",
      "type": "text",
      "field_type": "single_text",
      "config": {
        "label": "Name",
        "slug": "name",
        "external_id": "name",
        "description": "The name of the property.",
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
      "external_id": "address",
      "slug": "address",
      "label": "Address",
      "type": "location",
      "field_type": "single_location",
      "config": {
        "label": "Address",
        "slug": "address",
        "external_id": "address",
        "description": "The address of the property.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": false,
        "settings": {
          "has_map": false,
          "default_value": { "type": "current_location" }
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
- Without `has_map` or `default_value`, the setting stays as it is. Sending `default_value` replaces the whole default. Send `null` to remove it.
- Send `required`, `always_hidden` and `hidden_if_empty` with every field you update. Tape sets left-out switches to `false`. Without `description` and `show_description`, the help text stays as it is. See [Create and update fields](/docs/api/resource/field/overview#create-and-update-fields).
- Fields that aren't in the request stay unchanged.

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

- Every field you update needs `config.label`, even if the label stays the same. Without it, Tape rejects the request with `400` and `input_validation`. The message reads, for example, `Invalid input: data/fields/0/config must have required property 'label'`.

## Next steps

- [Location field value](/docs/api/resource/field-value/location): read and write the address of a record.
- [Field](/docs/api/resource/field/overview): the properties all field types share.
- [App](/docs/api/resource/app): create, update and delete apps with their fields.
- [Capabilities](/docs/api/capabilities): what `apps:edit` allows.
