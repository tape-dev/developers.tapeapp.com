---
id: date
title: Date field
sidebar_label: Date
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';
import MediaFrame from '@site/src/components/media-frame/media-frame.component';
import DateFieldSettingsPng from '@site/static/docs/api/resource/field/date/date-field-settings.png';

Use a date field to store a date, a date with a time, or a date range in a record.

Tape has two date field types. Both are the **Date** field in Tape:

- `single_date` holds one date.
- `range_date` holds a start date and an optional end date.

A date field has the [common field properties](/docs/api/resource/field/overview#common-properties) and `settings`. They decide whether a value has a time, an end date and a place in the calendar. They also decide how Tape shows it and which value a new record starts with. To read and write the dates of a record, see [Date field value](/docs/api/resource/field-value/date).

```json title="Date field object"
{
  "field_id": 2,
  "external_id": "installation_window",
  "slug": "installation_window",
  "label": "Installation Window",
  "type": "date",
  "field_type": "range_date",
  "config": {
    "label": "Installation Window",
    "slug": "installation_window",
    "external_id": "installation_window",
    "description": "The days the crew installs the panels.",
    "show_description": true,
    "required": false,
    "always_hidden": false,
    "hidden_if_empty": false,
    "primary": false,
    "settings": {
      "calendar": true,
      "time": "disabled",
      "end": "required",
      "is_due_date_of_status_field": false,
      "date_format": "long",
      "default_value": null
    }
  }
}
```

| Property | Type | Description | Example value |
| :-- | :-- | :-- | :-- |
| `type` | `string` | `"date"` for both date field types. | `"date"` |
| `field_type` | `string` | `"single_date"` or `"range_date"`. | `"range_date"` |
| `config.settings.calendar` | `boolean` | Shows the field in the Tape calendar and in iCal exports. Default: `false`. | `true` |
| `config.settings.time` | `string` | Whether a value has a time: `"disabled"`, `"enabled"` (default) or `"required"`. | `"disabled"` |
| `config.settings.end` | `string` | `range_date` only. Whether a value has an end date: `"enabled"` (default, optional), `"required"` or `"disabled"` (no end date). | `"required"` |
| `config.settings.is_due_date_of_status_field` | `boolean` | Uses this field as the due date of the app's [status field](/docs/api/resource/field/status), for example in **Focus**. Default: `false`. | `false` |
| `config.settings.date_format` | `string` | How Tape shows the date: `"full"`, `"long"`, `"short"`, `"numeric"` or `"relative"`. Missing when the field uses Tape's default format. See [Shared setting values](/docs/api/resource/field/overview#shared-setting-values). | `"long"` |
| `config.settings.default_value` | `object` | The date or range a record created in the Tape app starts with, or `null`. See [Date default value](/docs/api/resource/field/overview#date-default-value). A `single_date` field doesn't take `end` or `end_offset`. | `null` |

In Tape, `time` is the **Time** setting of the field. `"disabled"` is **Hidden**, `"enabled"` is **Shown**, `"required"` is **Required**. `end` is the **End date** setting.

<MediaFrame caption="The Time and End date settings of a date field."><img src={DateFieldSettingsPng} alt="Edit field menu of a Date field. The rows Time and End date are framed, both set to Shown" /></MediaFrame>

## App creation

Use the [create app endpoint](/docs/api/resource/app#create-an-app) to create date fields together with a new app.

<EndpointBadge method="POST" url="https://api.tapeapp.com/v1/app" />

The example creates an installations app for a solar installer in the workspace with ID `1`. The app gets a `single_date` field "Site Visit" with an optional time, which starts one week after the day a record is created. It also gets a `range_date` field "Installation Window" with whole days, a required end date and the long date format. The example leaves out other fields of an installations app, like "Customer" or "Address".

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
    "name": "Installations",
    "item_name": "Installation",
    "fields": [
      {
        "field_type": "single_date",
        "config": {
          "label": "Site Visit",
          "description": "When the technician checks the roof.",
          "required": true,
          "settings": {
            "calendar": true,
            "time": "enabled",
            "default_value": {
              "type": "relative_to_today",
              "start_offset": { "amount": 1, "unit": "week" }
            }
          }
        }
      },
      {
        "field_type": "range_date",
        "config": {
          "label": "Installation Window",
          "description": "The days the crew installs the panels.",
          "settings": {
            "calendar": true,
            "time": "disabled",
            "end": "required",
            "date_format": "long"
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
  "name": "Installations",
  "item_name": "Installation",
  "fields": [
    {
      "field_type": "single_date",
      "config": {
        "label": "Site Visit",
        "description": "When the technician checks the roof.",
        "required": true,
        "settings": {
          "calendar": true,
          "time": "enabled",
          "default_value": {
            "type": "relative_to_today",
            "start_offset": { "amount": 1, "unit": "week" }
          }
        }
      }
    },
    {
      "field_type": "range_date",
      "config": {
        "label": "Installation Window",
        "description": "The days the crew installs the panels.",
        "settings": {
          "calendar": true,
          "time": "disabled",
          "end": "required",
          "date_format": "long"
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
  "workspace_name": "Operations",
  "slug": "installations",
  "external_id": "installations",
  "name": "Installations",
  "record_name": "Installation",
  "item_name": "Installation",
  "type": "database",
  "position": 0,
  "config": {
    "item_name": "Installation",
    "name": "Installations"
  },
  "fields": [
    {
      "field_id": 1,
      "external_id": "site_visit",
      "slug": "site_visit",
      "label": "Site Visit",
      "type": "date",
      "field_type": "single_date",
      "config": {
        "label": "Site Visit",
        "slug": "site_visit",
        "external_id": "site_visit",
        "description": "When the technician checks the roof.",
        "show_description": true,
        "required": true,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": true,
        "settings": {
          "calendar": true,
          "time": "enabled",
          "is_due_date_of_status_field": false,
          "default_value": {
            "type": "relative_to_today",
            "start_offset": { "amount": 1, "unit": "week" }
          }
        }
      }
    },
    {
      "field_id": 2,
      "external_id": "installation_window",
      "slug": "installation_window",
      "label": "Installation Window",
      "type": "date",
      "field_type": "range_date",
      "config": {
        "label": "Installation Window",
        "slug": "installation_window",
        "external_id": "installation_window",
        "description": "The days the crew installs the panels.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": false,
        "settings": {
          "calendar": true,
          "time": "disabled",
          "end": "required",
          "is_due_date_of_status_field": false,
          "date_format": "long",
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

- Without `time`, a new field uses `"enabled"`. Without `end`, a new `range_date` field uses `"enabled"`. Without `calendar`, it's `false`.
- Without `date_format`, the field uses Tape's default format and the response has no `date_format`.
- Tape reads a date with a time in `default_value` in your timezone, like a date in a [record request](/docs/api/date-timezone).
- `default_value` applies to records created in the Tape app. Records you create through the API don't get it.
- Only one date field of an app can be the due date of the status field. If you set `is_due_date_of_status_field` on a field, Tape removes it from the other date fields of the app.
- Without `primary`, Tape makes the first field of the request the primary field. Here, that's "Site Visit".
- A new field with a `description` shows it as help text (`show_description` is `true`). Send `"show_description": false` to hide it.

**Requirements:** `apps:edit`, and a workspace role that may edit apps in the workspace. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

- A `time` other than `"disabled"`, `"enabled"` or `"required"`, or an `end` other than `"enabled"`, `"required"` or `"disabled"`, returns `400`.
- A `date_format` other than `"full"`, `"long"`, `"short"`, `"numeric"`, `"relative"` or `"visual"` returns `400`.
- A `default_value` with an unknown `type`, an invalid date, an `end` before `start`, or `end` or `end_offset` on a `single_date` field returns `400`.

## App update

Use the [update app endpoint](/docs/api/resource/app#update-an-app) to create new date fields in an app or to change existing ones.

<EndpointBadge method="PUT" url="https://api.tapeapp.com/v1/app/{appId}" />

The example makes a time required for the "Site Visit" field (ID `1`) and makes the end date of the "Installation Window" field (ID `2`) optional. The request sends `calendar`, `time` and `end` of both fields. It leaves out `date_format` and `default_value`, so they stay as they are.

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
          "label": "Site Visit",
          "description": "When the technician checks the roof.",
          "required": true,
          "settings": {
            "calendar": true,
            "time": "required",
            "is_due_date_of_status_field": false
          }
        }
      },
      {
        "field_id": 2,
        "config": {
          "label": "Installation Window",
          "description": "The days the crew installs the panels.",
          "required": false,
          "settings": {
            "calendar": true,
            "time": "disabled",
            "end": "enabled",
            "is_due_date_of_status_field": false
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
        "label": "Site Visit",
        "description": "When the technician checks the roof.",
        "required": true,
        "settings": {
          "calendar": true,
          "time": "required",
          "is_due_date_of_status_field": false
        }
      }
    },
    {
      "field_id": 2,
      "config": {
        "label": "Installation Window",
        "description": "The days the crew installs the panels.",
        "required": false,
        "settings": {
          "calendar": true,
          "time": "disabled",
          "end": "enabled",
          "is_due_date_of_status_field": false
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
  "workspace_name": "Operations",
  "slug": "installations",
  "external_id": "installations",
  "name": "Installations",
  "record_name": "Installation",
  "item_name": "Installation",
  "type": "database",
  "position": 0,
  "config": {
    "item_name": "Installation",
    "name": "Installations"
  },
  "fields": [
    {
      "field_id": 1,
      "external_id": "site_visit",
      "slug": "site_visit",
      "label": "Site Visit",
      "type": "date",
      "field_type": "single_date",
      "config": {
        "label": "Site Visit",
        "slug": "site_visit",
        "external_id": "site_visit",
        "description": "When the technician checks the roof.",
        "show_description": true,
        "required": true,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": true,
        "settings": {
          "calendar": true,
          "time": "required",
          "is_due_date_of_status_field": false,
          "default_value": {
            "type": "relative_to_today",
            "start_offset": { "amount": 1, "unit": "week" }
          }
        }
      }
    },
    {
      "field_id": 2,
      "external_id": "installation_window",
      "slug": "installation_window",
      "label": "Installation Window",
      "type": "date",
      "field_type": "range_date",
      "config": {
        "label": "Installation Window",
        "slug": "installation_window",
        "external_id": "installation_window",
        "description": "The days the crew installs the panels.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": false,
        "settings": {
          "calendar": true,
          "time": "disabled",
          "end": "enabled",
          "is_due_date_of_status_field": false,
          "date_format": "long",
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

- A field with `field_id` updates that field. A field without `field_id` creates a new field and needs a `field_type`.
- Send `calendar`, `time` and `end` with every update of a date field. Tape sets a missing `time` to `"enabled"` and a missing `calendar` of a `single_date` field to `false`. Changing `time` also changes the dates in existing records. If you switch a `single_date` field to `"disabled"`, its dates lose their time. If you switch a field from `"disabled"` to `"enabled"` or `"required"`, or leave `time` out of the update, its whole days become dates with a time. On a `range_date` field, an update can't switch the time off. There, `"disabled"` only keeps a time that is already off. Switch it off in Tape. Without `end`, an end date that is `"disabled"` stays `"disabled"`, and any other becomes `"enabled"`.
- Without `date_format` or `default_value`, they stay as they are. Send `null` to go back to the default format or to remove the default value. `"date_format": "visual"` changes nothing.
- Send `required`, `always_hidden` and `hidden_if_empty` with every field you update. Tape sets left-out switches to `false`. Without `description` and `show_description`, the help text stays as it is. See [Create and update fields](/docs/api/resource/field/overview#create-and-update-fields).
- Fields that aren't in the request stay unchanged.

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

- Every field you update needs `config.label`, even if the label stays the same. Without it, Tape rejects the request with `400` and `input_validation`. The message reads, for example, `Invalid input: data/fields/0/config must have required property 'label'`.
- A `time` other than `"disabled"`, `"enabled"` or `"required"`, or an `end` other than `"enabled"`, `"required"` or `"disabled"`, returns `400`.

## Next steps

- [Date field value](/docs/api/resource/field-value/date): read and write the dates of a record.
- [Date & timezone](/docs/api/date-timezone): date formats, calendar days and timezones in the API.
- [Status field](/docs/api/resource/field/status): the field a due date belongs to.
- [Field](/docs/api/resource/field/overview): the properties all field types share.
- [App](/docs/api/resource/app): create, update and delete apps with their fields.
- [Capabilities](/docs/api/capabilities): what `apps:edit` allows.
