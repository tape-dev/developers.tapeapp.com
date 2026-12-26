---
id: number
title: Number field
sidebar_label: Number
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';

Use a number field to store an amount, a quantity or any other number in a record.

Tape has one number field type. `number` is the **Number** field. It holds one number per record.

A number field has the [common field properties](/docs/api/resource/field/overview#common-properties) and the `settings` below. To read and write the number of a record, see [Number field value](/docs/api/resource/field-value/number).

```json title="Number field object"
{
  "field_id": 2,
  "external_id": "closing_amount",
  "slug": "closing_amount",
  "label": "Closing Amount",
  "type": "number",
  "field_type": "number",
  "config": {
    "label": "Closing Amount",
    "slug": "closing_amount",
    "external_id": "closing_amount",
    "description": "The amount of the deal.",
    "show_description": true,
    "required": false,
    "always_hidden": false,
    "hidden_if_empty": false,
    "primary": false,
    "settings": {
      "unit_location": "suffix",
      "decimals": 2,
      "unit_label": "€",
      "unit": "€",
      "suffix": "€",
      "number_format": "currency",
      "disallow_negative_values": true,
      "hide_thousand_separator": false,
      "default_value": null,
      "colors": {
        "enabled": false,
        "static_color": null,
        "rules": []
      }
    }
  }
}
```

| Property | Type | Description | Example value |
| :-- | :-- | :-- | :-- |
| `type` | `string` | `"number"`. | `"number"` |
| `field_type` | `string` | `"number"`. | `"number"` |
| `config.settings.decimals` | `number` or `null` | Number of decimal places, from 0 to 8. `null` means automatic precision. A new field without `decimals` gets `0`. | `2` |
| `config.settings.prefix` | `string` | Text shown before the value, for example `"$"`. A short text. Missing when the field has none. Send `null` to remove it. | `"$"` |
| `config.settings.suffix` | `string` | Text shown after the value, for example `"kg"`. A short text. Missing when the field has none. Send `null` to remove it. | `"€"` |
| `config.settings.unit` | `string` | Older single-label setting, kept for compatibility. One label shown with the value. With both a prefix and a suffix, `unit` holds only the prefix. Tape ignores `unit` when the request has `prefix` or `suffix`. | `"€"` |
| `config.settings.unit_location` | `string` | Where Tape shows the labels: `"prefix"`, `"suffix"` or `"prefix_and_suffix"`. Without `unit_location`, Tape sets it from the labels the field has after the request when you send `prefix` or `suffix`. With `unit` alone, Tape places the unit of a new field before the value unless `unit_location` is `"suffix"`. An update with `unit` alone stores the unit as the prefix and doesn't change `unit_location`, so a field with `"suffix"` doesn't show the new unit. Send `unit_location` together with `unit`. | `"suffix"` |
| `config.settings.unit_label` (read-only) | `string` | Same as `unit`, kept for backwards compatibility. | `"€"` |
| `config.settings.number_format` | `string` | How Tape shows the value: `"number"` (default), `"percent"`, `"currency"` or `"compact"` (`1.2k`, `3.4M`). `"percent"` shows the stored fraction, so `0.25` shows as `25%`. `decimals` then counts the places of the fraction. Send `2` for whole percents, `4` for two decimal places, or `null`. With `0`, Tape rounds `0.25` to `0`. Send `null` to go back to `"number"`. | `"currency"` |
| `config.settings.hide_thousand_separator` | `boolean` | Whether Tape shows the value without thousands separators (`1000000` instead of `1,000,000`). Default: `false`. | `false` |
| `config.settings.disallow_negative_values` | `boolean` | Whether the Tape app refuses negative values. Record requests through the API aren't checked, see [Rules the Tape app enforces](/docs/api/resource/field/overview#rules-the-tape-app-enforces). Default: `false`. | `true` |
| `config.settings.default_value` | `number` | The value a record created in the Tape app starts with, or `null`. A number outside the supported range returns `400`. See [Default values](/docs/api/resource/field/overview#default-values). | `null` |
| `config.settings.colors` | `object` | How Tape colors the values. See [Colors](#colors). | |

### Colors

`colors` decides the color of the values:

| Property | Type | Description |
| :-- | :-- | :-- |
| `enabled` | `boolean` | Required when you send `colors`. `true`: each value takes the color of the first rule in `rules` it matches, and the regular color if it matches none. `false`: every value takes `static_color`. |
| `static_color` | `string` or `null` | The color of every value while `enabled` is `false`. `null` for the regular color. |
| `rules` | `array` | A limited number of rules, in the order Tape checks them. Each rule has `id`, `color`, `comparison` and `value`. |
| `rules[].id` | `string` | Identifies the rule. Send it back to keep a rule, leave it out for a new rule. Tape creates the ID. |
| `rules[].color` | `string` | `"default"`, `"gray"`, `"brown"`, `"orange"`, `"yellow"`, `"green"`, `"blue"`, `"purple"`, `"pink"` or `"red"`. |
| `rules[].comparison` | `string` | `"greater_than"`, `"greater_than_or_equal"`, `"less_than"`, `"less_than_or_equal"`, `"equals"` or `"not_equal"`. |
| `rules[].value` | `number` or `null` | Required. The value Tape compares with. A rule with `null` matches nothing. |

Sending `colors` replaces the whole setting. Rules you leave out are removed. Send `null` to remove every color. A field without colors returns `{ "enabled": false, "static_color": null, "rules": [] }`.

## App creation

Use the [create app endpoint](/docs/api/resource/app#create-an-app) to create number fields together with a new app.

<EndpointBadge method="POST" url="https://api.tapeapp.com/v1/app" />

The example creates a deals app in the workspace with ID `1`. The app gets a `single_text` field "Deal Name" and a `number` field "Closing Amount" with two decimal places, the suffix "€", the currency format and no negative values.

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
    "name": "Deals",
    "item_name": "Deal",
    "fields": [
      {
        "field_type": "single_text",
        "config": {
          "label": "Deal Name",
          "description": "The name of the deal.",
          "required": true
        }
      },
      {
        "field_type": "number",
        "config": {
          "label": "Closing Amount",
          "description": "The amount of the deal.",
          "required": false,
          "settings": {
            "decimals": 2,
            "suffix": "€",
            "number_format": "currency",
            "disallow_negative_values": true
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
  "name": "Deals",
  "item_name": "Deal",
  "fields": [
    {
      "field_type": "single_text",
      "config": {
        "label": "Deal Name",
        "description": "The name of the deal.",
        "required": true
      }
    },
    {
      "field_type": "number",
      "config": {
        "label": "Closing Amount",
        "description": "The amount of the deal.",
        "required": false,
        "settings": {
          "decimals": 2,
          "suffix": "€",
          "number_format": "currency",
          "disallow_negative_values": true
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
  "slug": "deals",
  "external_id": "deals",
  "name": "Deals",
  "record_name": "Deal",
  "item_name": "Deal",
  "type": "database",
  "position": 0,
  "config": {
    "item_name": "Deal",
    "name": "Deals"
  },
  "fields": [
    {
      "field_id": 1,
      "external_id": "deal_name",
      "slug": "deal_name",
      "label": "Deal Name",
      "type": "text",
      "field_type": "single_text",
      "config": {
        "label": "Deal Name",
        "slug": "deal_name",
        "external_id": "deal_name",
        "description": "The name of the deal.",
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
      "external_id": "closing_amount",
      "slug": "closing_amount",
      "label": "Closing Amount",
      "type": "number",
      "field_type": "number",
      "config": {
        "label": "Closing Amount",
        "slug": "closing_amount",
        "external_id": "closing_amount",
        "description": "The amount of the deal.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": false,
        "settings": {
          "unit_location": "suffix",
          "decimals": 2,
          "unit_label": "€",
          "unit": "€",
          "suffix": "€",
          "number_format": "currency",
          "disallow_negative_values": true,
          "hide_thousand_separator": false,
          "default_value": null,
          "colors": {
            "enabled": false,
            "static_color": null,
            "rules": []
          }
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

- Without `decimals`, the field gets `0` decimal places. Send `"decimals": null` for automatic precision.
- Tape sets `unit_location` from the labels you send. Here, the field has only a suffix, so it's `"suffix"`.
- `unit` and `unit_location` work as before. A request with `unit` and without `prefix` and `suffix` stores one label.
- Without `primary`, Tape makes the first field of the request the primary field. Here, that's "Deal Name".
- A new field with a `description` shows it as help text (`show_description` is `true`). Send `"show_description": false` to hide it.
- `default_value` applies to records created in the Tape app. Records you create through the API don't get it.

**Requirements:** `apps:edit`, and a workspace role that may edit apps in the workspace. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

- `decimals` below 0 or above 8 returns `400`.
- A `prefix`, `suffix` or `unit` that is too long returns `400`.
- A negative `default_value` on a field with `"disallow_negative_values": true` returns `400`.
- Too many color `rules`, two rules with the same `id`, or an unknown `color` or `comparison` returns `400`.

## App update

Use the [update app endpoint](/docs/api/resource/app#update-an-app) to create new number fields in an app or to change existing ones.

<EndpointBadge method="PUT" url="https://api.tapeapp.com/v1/app/{appId}" />

The example changes the "Closing Amount" field (ID `2`) of the deals app to US dollars. The prefix becomes "$", the suffix is removed, and amounts below `1000` show in red. The "Deal Name" field isn't in the request, so it stays unchanged.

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
          "label": "Closing Amount",
          "description": "The amount of the deal in US dollars.",
          "required": false,
          "settings": {
            "prefix": "$",
            "suffix": null,
            "colors": {
              "enabled": true,
              "rules": [
                { "color": "red", "comparison": "less_than", "value": 1000 }
              ]
            }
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
        "label": "Closing Amount",
        "description": "The amount of the deal in US dollars.",
        "required": false,
        "settings": {
          "prefix": "$",
          "suffix": null,
          "colors": {
            "enabled": true,
            "rules": [
              { "color": "red", "comparison": "less_than", "value": 1000 }
            ]
          }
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
  "slug": "deals",
  "external_id": "deals",
  "name": "Deals",
  "record_name": "Deal",
  "item_name": "Deal",
  "type": "database",
  "position": 0,
  "config": {
    "item_name": "Deal",
    "name": "Deals"
  },
  "fields": [
    {
      "field_id": 1,
      "external_id": "deal_name",
      "slug": "deal_name",
      "label": "Deal Name",
      "type": "text",
      "field_type": "single_text",
      "config": {
        "label": "Deal Name",
        "slug": "deal_name",
        "external_id": "deal_name",
        "description": "The name of the deal.",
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
      "external_id": "closing_amount",
      "slug": "closing_amount",
      "label": "Closing Amount",
      "type": "number",
      "field_type": "number",
      "config": {
        "label": "Closing Amount",
        "slug": "closing_amount",
        "external_id": "closing_amount",
        "description": "The amount of the deal in US dollars.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": false,
        "settings": {
          "unit_location": "prefix",
          "decimals": 2,
          "unit_label": "$",
          "unit": "$",
          "prefix": "$",
          "number_format": "currency",
          "disallow_negative_values": true,
          "hide_thousand_separator": false,
          "default_value": null,
          "colors": {
            "enabled": true,
            "static_color": null,
            "rules": [
              {
                "id": "0bead3f4-4528-4703-a388-195ea640268e",
                "color": "red",
                "comparison": "less_than",
                "value": 1000
              }
            ]
          }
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
- Settings you leave out keep their values. Here, `decimals`, `number_format` and `disallow_negative_values` stay as they were.
- When you send `prefix` or `suffix` without `unit_location`, Tape sets it from the labels the field has after the request. Sending only one of `prefix` and `suffix` keeps the other label.
- Changing `decimals` to a number rounds the stored values of the field to that number of decimal places. Changing it to `null` keeps the stored values as they are.
- Changing the labels, `number_format`, `hide_thousand_separator` or `colors` changes only how Tape shows the values.
- Send `required`, `always_hidden` and `hidden_if_empty` with every field you update. Tape sets left-out switches to `false`. Without `description` and `show_description`, the help text stays as it is. See [Create and update fields](/docs/api/resource/field/overview#create-and-update-fields).
- Fields that aren't in the request stay unchanged.

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

- Every field you update needs `config.label`, even if the label stays the same. Without it, Tape rejects the request with `400` and `input_validation`. The message reads, for example, `Invalid input: data/fields/0/config must have required property 'label'`.
- `decimals` below 0 or above 8 returns `400`.
- A negative `default_value` in the request returns `400` if the field disallows negative values after the request.

## Next steps

- [Number field value](/docs/api/resource/field-value/number): read and write the number of a record.
- [Calculation field](/docs/api/resource/field/calculation): compute numbers from other fields.
- [Field](/docs/api/resource/field/overview): the properties all field types share.
- [App](/docs/api/resource/app): create, update and delete apps with their fields.
- [Capabilities](/docs/api/capabilities): what `apps:edit` allows.
