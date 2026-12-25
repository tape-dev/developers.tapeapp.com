---
id: category
title: Category field
sidebar_label: Category
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';

Use a category field to let a record pick from a fixed list of options, like a pipeline stage or a product.

Tape has two category field types:

- `single_category` is the **Single select** field. A record holds at most one option.
- `multi_category` is the **Multiple select** field. A record can hold several options.

A category field has the [common field properties](/docs/api/resource/field/overview#common-properties) and `settings` with its options, their order and the options a new record starts with. To read and set the selected options of a record, see [Category field value](/docs/api/resource/field-value/category).

```json title="Category field object"
{
  "field_id": 1,
  "external_id": "pipeline_stage",
  "slug": "pipeline_stage",
  "label": "Pipeline Stage",
  "type": "category",
  "field_type": "single_category",
  "config": {
    "label": "Pipeline Stage",
    "slug": "pipeline_stage",
    "external_id": "pipeline_stage",
    "description": "The current stage of the lead in the sales pipeline.",
    "show_description": true,
    "required": true,
    "always_hidden": false,
    "hidden_if_empty": false,
    "primary": true,
    "settings": {
      "multiple": false,
      "layout": "dropdown",
      "options": [
        { "id": 1, "text": "New", "color": "6E7174" },
        { "id": 2, "text": "Contacted", "color": "0077DE" },
        { "id": 3, "text": "Won", "color": "00866A", "description": "The contract is signed." },
        { "id": 4, "text": "Lost", "color": "FE001A" }
      ],
      "sorting": "custom",
      "show_option_icons": false,
      "default_value": [1]
    }
  }
}
```

| Property | Type | Description | Example value |
| :-- | :-- | :-- | :-- |
| `type` | `string` | `"category"` for both category field types. | `"category"` |
| `field_type` | `string` | `"single_category"` or `"multi_category"`. | `"single_category"` |
| `config.settings.multiple` (read-only) | `boolean` | `false` for `single_category`, `true` for `multi_category`. | `false` |
| `config.settings.layout` | `string` | Older layout setting: `"dropdown"` (default), `"list"` or `"inline"`. Only Classic, the record experience before Tape 2.0, uses it. Everywhere else, Tape stores and returns the value, but it doesn't change how the options look. Set that in the record layout of the app. | `"dropdown"` |
| `config.settings.options` | `array` | The options of the field, in their order. This is always the custom order. `sorting` doesn't change it, so for an alphabetical list, sort the options by `text` in your code. | |
| `config.settings.options[].id` | `number` | ID of the option. Use it to change the option or to select it in a record. | `2` |
| `config.settings.options[].text` | `string` | Label of the option. Required for every option you send. | `"Contacted"` |
| `config.settings.options[].color` | `string` | Color of the option. Responses return a hex value without `#`. See [Option colors](#option-colors). | `"0077DE"` |
| `config.settings.options[].icon` | `object` | Icon of the option. See [Icon](/docs/api/resource/icon). Missing when the option has none. In an update, send `null` to remove it. | `{ "type": "graphic", "id": "person" }` |
| `config.settings.options[].description` | `string` | Short explanation that users see when they pick a value. A description that is too long returns `400`. Missing when the option has none. In an update, send `null` or `""` to remove it. | `"The contract is signed."` |
| `config.settings.options_to_delete` (write-only) | `array` | App update only. The IDs of the options to delete. | `[{ "id": 4 }]` |
| `config.settings.sorting` | `string` | Order in which Tape offers the options: `"custom"` (default), `"alphabetical"` or `"alphabetical_reverse"`. | `"custom"` |
| `config.settings.show_option_icons` | `boolean` | Whether the options can show their icon next to their text. In a record layout or form, the field shows the icons only when its field block also has `category_show_option_icons` set to `true`, see [Style keys of a field block](/docs/api/resource/block#style-keys-of-a-field-block). Default: `false`. | `false` |
| `config.settings.default_value` | `array` | The options a record created in the Tape app starts with. Responses return option IDs, `[]` for none. Send option IDs or exact option texts. A `single_category` field takes at most one option. See [Default values](/docs/api/resource/field/overview#default-values). | `[1]` |

### Option colors

Send a color by name or as its hex value without `#`. Tape reads names case-insensitively.

An unknown color gives the option the `default` color (`CDCCC9`), without an error. This includes a hex value with `#`.

| Name | Hex value |
| :-- | :-- |
| `default` | `CDCCC9` |
| `gray` | `6E7174` |
| `brown` | `8B2E00` |
| `orange` | `F45D00` |
| `yellow` | `DEA700` |
| `green` | `00866A` |
| `blue` | `0077DE` |
| `purple` | `6724DD` |
| `pink` | `DC0080` |
| `red` | `FE001A` |

## App creation

Use the [create app endpoint](/docs/api/resource/app#create-an-app) to create category fields together with a new app.

<EndpointBadge method="POST" url="https://api.tapeapp.com/v1/app" />

The example creates a leads app for a solar installer in the workspace with ID `1`. The app gets a `single_category` field "Pipeline Stage", where a new lead starts in "New", and a `multi_category` field "Products" with its options sorted A to Z. The example leaves out other fields of a leads app, like "Name" or "Company".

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
    "name": "Leads",
    "item_name": "Lead",
    "fields": [
      {
        "field_type": "single_category",
        "config": {
          "label": "Pipeline Stage",
          "description": "The current stage of the lead in the sales pipeline.",
          "required": true,
          "settings": {
            "options": [
              { "text": "New", "color": "gray" },
              { "text": "Contacted", "color": "blue" },
              { "text": "Won", "color": "green", "description": "The contract is signed." },
              { "text": "Lost", "color": "red" }
            ],
            "default_value": ["New"]
          }
        }
      },
      {
        "field_type": "multi_category",
        "config": {
          "label": "Products",
          "description": "The products the lead is interested in.",
          "settings": {
            "layout": "list",
            "sorting": "alphabetical",
            "options": [
              { "text": "Solar panels", "color": "yellow" },
              { "text": "Battery storage", "color": "green" },
              { "text": "Heat pump" }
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
  "workspace_id": 1,
  "name": "Leads",
  "item_name": "Lead",
  "fields": [
    {
      "field_type": "single_category",
      "config": {
        "label": "Pipeline Stage",
        "description": "The current stage of the lead in the sales pipeline.",
        "required": true,
        "settings": {
          "options": [
            { "text": "New", "color": "gray" },
            { "text": "Contacted", "color": "blue" },
            { "text": "Won", "color": "green", "description": "The contract is signed." },
            { "text": "Lost", "color": "red" }
          ],
          "default_value": ["New"]
        }
      }
    },
    {
      "field_type": "multi_category",
      "config": {
        "label": "Products",
        "description": "The products the lead is interested in.",
        "settings": {
          "layout": "list",
          "sorting": "alphabetical",
          "options": [
            { "text": "Solar panels", "color": "yellow" },
            { "text": "Battery storage", "color": "green" },
            { "text": "Heat pump" }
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
  "workspace_name": "Sales",
  "slug": "leads",
  "external_id": "leads",
  "name": "Leads",
  "record_name": "Lead",
  "item_name": "Lead",
  "type": "database",
  "position": 0,
  "config": {
    "item_name": "Lead",
    "name": "Leads"
  },
  "fields": [
    {
      "field_id": 1,
      "external_id": "pipeline_stage",
      "slug": "pipeline_stage",
      "label": "Pipeline Stage",
      "type": "category",
      "field_type": "single_category",
      "config": {
        "label": "Pipeline Stage",
        "slug": "pipeline_stage",
        "external_id": "pipeline_stage",
        "description": "The current stage of the lead in the sales pipeline.",
        "show_description": true,
        "required": true,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": true,
        "settings": {
          "multiple": false,
          "layout": "dropdown",
          "options": [
            { "id": 1, "text": "New", "color": "6E7174" },
            { "id": 2, "text": "Contacted", "color": "0077DE" },
            { "id": 3, "text": "Won", "color": "00866A", "description": "The contract is signed." },
            { "id": 4, "text": "Lost", "color": "FE001A" }
          ],
          "sorting": "custom",
          "show_option_icons": false,
          "default_value": [1]
        }
      }
    },
    {
      "field_id": 2,
      "external_id": "products",
      "slug": "products",
      "label": "Products",
      "type": "category",
      "field_type": "multi_category",
      "config": {
        "label": "Products",
        "slug": "products",
        "external_id": "products",
        "description": "The products the lead is interested in.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": false,
        "settings": {
          "multiple": true,
          "layout": "list",
          "options": [
            { "id": 5, "text": "Solar panels", "color": "DEA700" },
            { "id": 6, "text": "Battery storage", "color": "00866A" },
            { "id": 7, "text": "Heat pump", "color": "6E7174" }
          ],
          "sorting": "alphabetical",
          "show_option_icons": false,
          "default_value": []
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

- Tape keeps the order of `options` from the request. `sorting` decides the order in which Tape offers them.
- Without `layout`, a new field uses `"dropdown"`. Without `sorting`, it uses `"custom"`.
- Without `color`, a new option is gray (`6E7174`). Here, that's "Heat pump".
- New options have no IDs yet, so name them by their exact `text` in `default_value`. Responses return option IDs.
- `default_value` applies to records created in the Tape app. Records you create through the API don't get it.
- Without `primary`, Tape makes the first field of the request the primary field. Here, that's "Pipeline Stage".
- A new field with a `description` shows it as help text (`show_description` is `true`). Send `"show_description": false` to hide it.

**Requirements:** `apps:edit`, and a workspace role that may edit apps in the workspace. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

- An option without `text`, or with a `text` that is too long, returns `400`.
- An option icon ID that Tape doesn't support returns `400`.
- A `layout` other than `"dropdown"`, `"list"` or `"inline"` returns `400`.
- A `sorting` other than `"custom"`, `"alphabetical"` or `"alphabetical_reverse"` returns `400`.
- A `default_value` entry that names no option of the field, names an option twice, or a text that more than one option has, returns `400`. More than one entry on a `single_category` field returns `400`.
- An option `description` that is too long returns `400`.

## App update

Use the [update app endpoint](/docs/api/resource/app#update-an-app) to create new category fields in an app or to change existing ones.

<EndpointBadge method="PUT" url="https://api.tapeapp.com/v1/app/{appId}" />

The example changes the "Pipeline Stage" field (ID `1`) of the leads app. It adds the option "Negotiating" with a description between "Contacted" and "Won", changes the color of "Lost" to orange and sets `layout` to `"list"`. The "Products" field isn't in the request, so it stays unchanged.

Find the app ID and the field IDs in the [Developer view of the app](/docs/api/resource/app#find-app-and-field-ids). Find the option IDs in `config.settings.options` of the field, for example with [Retrieve a single app](/docs/api/resource/app#retrieve-a-single-app).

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
          "label": "Pipeline Stage",
          "required": true,
          "settings": {
            "layout": "list",
            "options": [
              { "id": 1, "text": "New", "color": "gray" },
              { "id": 2, "text": "Contacted", "color": "blue" },
              { "text": "Negotiating", "color": "yellow", "description": "Price and terms are being discussed." },
              { "id": 3, "text": "Won", "color": "green" },
              { "id": 4, "text": "Lost", "color": "orange" }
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
      "field_id": 1,
      "config": {
        "label": "Pipeline Stage",
        "required": true,
        "settings": {
          "layout": "list",
          "options": [
            { "id": 1, "text": "New", "color": "gray" },
            { "id": 2, "text": "Contacted", "color": "blue" },
            { "text": "Negotiating", "color": "yellow", "description": "Price and terms are being discussed." },
            { "id": 3, "text": "Won", "color": "green" },
            { "id": 4, "text": "Lost", "color": "orange" }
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
  "workspace_name": "Sales",
  "slug": "leads",
  "external_id": "leads",
  "name": "Leads",
  "record_name": "Lead",
  "item_name": "Lead",
  "type": "database",
  "position": 0,
  "config": {
    "item_name": "Lead",
    "name": "Leads"
  },
  "fields": [
    {
      "field_id": 1,
      "external_id": "pipeline_stage",
      "slug": "pipeline_stage",
      "label": "Pipeline Stage",
      "type": "category",
      "field_type": "single_category",
      "config": {
        "label": "Pipeline Stage",
        "slug": "pipeline_stage",
        "external_id": "pipeline_stage",
        "description": "The current stage of the lead in the sales pipeline.",
        "show_description": true,
        "required": true,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": true,
        "settings": {
          "multiple": false,
          "layout": "list",
          "options": [
            { "id": 1, "text": "New", "color": "6E7174" },
            { "id": 2, "text": "Contacted", "color": "0077DE" },
            { "id": 8, "text": "Negotiating", "color": "DEA700", "description": "Price and terms are being discussed." },
            { "id": 3, "text": "Won", "color": "00866A", "description": "The contract is signed." },
            { "id": 4, "text": "Lost", "color": "F45D00" }
          ],
          "sorting": "custom",
          "show_option_icons": false,
          "default_value": [1]
        }
      }
    },
    {
      "field_id": 2,
      "external_id": "products",
      "slug": "products",
      "label": "Products",
      "type": "category",
      "field_type": "multi_category",
      "config": {
        "label": "Products",
        "slug": "products",
        "external_id": "products",
        "description": "The products the lead is interested in.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": false,
        "settings": {
          "multiple": true,
          "layout": "list",
          "options": [
            { "id": 5, "text": "Solar panels", "color": "DEA700" },
            { "id": 6, "text": "Battery storage", "color": "00866A" },
            { "id": 7, "text": "Heat pump", "color": "6E7174" }
          ],
          "sorting": "alphabetical",
          "show_option_icons": false,
          "default_value": []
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
- An option with `id` changes that option. To rename it, send its `id` with the new `text`. An option without `id` creates a new option.
- An option's `color`, `icon` and `description` that you leave out stay as they are. Here, "Won" keeps its description.
- Options you leave out of `options` stay unchanged. To set a new order, send all existing options in that order.
- If you send only some of the options, their place in the list can change, also when you only rename or add one. To keep the order, send all options in the order you want.
- To delete options, list their IDs in `settings.options_to_delete`, for example `"options_to_delete": [{ "id": 4 }]`. Tape also accepts plain IDs, such as `[4]`. An option that is also in `options` stays. A deleted option also leaves `default_value`.
- `default_value` names options by ID or exact text, as the options are after the request. Sending it replaces the whole default value. Send `null` or `[]` to remove it. Without it, it stays as it is.
- Without `layout`, `sorting` or `show_option_icons`, the field keeps them.
- Send `required`, `always_hidden` and `hidden_if_empty` with every field you update. Tape sets left-out switches to `false`. Without `description` and `show_description`, the help text stays as it is. See [Create and update fields](/docs/api/resource/field/overview#create-and-update-fields).
- Fields that aren't in the request stay unchanged.

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

- Every field you update needs `config.label`, even if the label stays the same. Without it, Tape rejects the request with `400` and `input_validation`. The message reads, for example, `Invalid input: data/fields/0/config must have required property 'label'`.
- An option without `text`, or with a `text` that is too long, returns `400`.
- An option icon ID that Tape doesn't support returns `400`.
- An option ID in `options`, `options_to_delete` or `default_value` that doesn't belong to the field returns `400`.
- A `layout` other than `"dropdown"`, `"list"` or `"inline"` returns `400`.
- With `reject_deletions=true`, `options_to_delete` returns `400` with `deletions_rejected`.

## Next steps

- [Category field value](/docs/api/resource/field-value/category): read and set the selected options of a record.
- [Status field](/docs/api/resource/field/status): options that mark a record as open or done.
- [Field](/docs/api/resource/field/overview): the properties all field types share.
- [App](/docs/api/resource/app): create, update and delete apps with their fields.
- [Capabilities](/docs/api/capabilities): what `apps:edit` allows.
