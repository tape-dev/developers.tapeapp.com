---
id: missing-types
title: Created and last edited fields
sidebar_label: Created and last edited fields
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';

Use these field types to show when a record was created or last edited, and by whom.

:::info Looking for a Podio field type?
Tape has no `money`, `duration` or `progress` field type. Use a `number` field. See [Podio field types](/docs/api/resource/field/overview#podio-field-types).
:::

| `field_type` | Field in Tape | `type` | `settings` |
| :-- | :-- | :-- | :-- |
| `created_on` | **Created on** | `created_at` | `show_time` (`boolean`): whether Tape shows the time next to the date. `date_format` (`string`): how Tape shows the date. |
| `created_by` | **Created by** | `created_by` | none, the field returns no `settings` |
| `last_modified_on` | **Last edited on** | `last_modified_at` | `show_time` (`boolean`): whether Tape shows the time next to the date. `date_format` (`string`): how Tape shows the date. |
| `last_modified_by` | **Last edited by** | `last_modified_by` | none, the field returns no `settings` |

`date_format` is `"full"`, `"long"`, `"short"`, `"numeric"` or `"relative"`. A field without `date_format` uses Tape's default format and returns no `date_format`. A new field without `show_time` gets `true`. See [Shared setting values](/docs/api/resource/field/overview#shared-setting-values).

Create and update these fields with the [create app endpoint](/docs/api/resource/app#create-an-app) and the [update app endpoint](/docs/api/resource/app#update-an-app), like the other field types. They have the [common field properties](/docs/api/resource/field/overview#common-properties).

The example adds a "Created on" field that shows the time and the short date format to an existing app. Find the app ID in the [Developer view of the app](/docs/api/resource/app#find-app-and-field-ids).

<EndpointBadge method="PUT" url="https://api.tapeapp.com/v1/app/{appId}" />

```json title="Request"
{
  "fields": [
    {
      "field_type": "created_on",
      "config": {
        "label": "Created on",
        "settings": { "show_time": true, "date_format": "short" }
      }
    }
  ]
}
```

The response contains the whole app. The example shows only the new field.

```json title="Response (excerpt)"
{
  "field_id": 5,
  "external_id": "created_on",
  "slug": "created_on",
  "label": "Created on",
  "type": "created_at",
  "field_type": "created_on",
  "config": {
    "label": "Created on",
    "slug": "created_on",
    "external_id": "created_on",
    "show_description": false,
    "required": false,
    "always_hidden": false,
    "hidden_if_empty": false,
    "primary": false,
    "settings": {
      "show_time": true,
      "date_format": "short"
    }
  }
}
```

**General behavior**

- Tape fills the values of these fields. You can't write them.
- In an update, without `date_format`, the format stays as it is. Send `null` to go back to the default format. A field that still uses an older display returns `"visual"`. You can send it back, but it changes nothing.
- Field updates follow the rules in [Create and update fields](/docs/api/resource/field/overview#create-and-update-fields).
- A record response doesn't list these values in `fields`. Read them from the record properties `created_on`, `created_by`, `last_modified_on` and `last_modified_by`.

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

- A `date_format` other than `"full"`, `"long"`, `"short"`, `"numeric"`, `"relative"` or `"visual"` returns `400`.

## Next steps

- [Record](/docs/api/resource/record#retrieve-a-record): read when a record was created and last edited.
- [Field value](/docs/api/resource/field-value/overview#field-type): which field values Tape computes and you can't write.
- [Field](/docs/api/resource/field/overview): all field types and the properties they share.
- [App](/docs/api/resource/app): create, update and delete apps with their fields.
- [Capabilities](/docs/api/capabilities): what `apps:edit` allows.
