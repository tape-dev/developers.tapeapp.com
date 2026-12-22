---
id: attachment
title: Attachment field
sidebar_label: Attachment
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';

Use an attachment field to store files like PDFs, spreadsheets or images in a record.

Tape has two attachment field types. Both are the **Files** field in Tape:

- `single_attachment` holds one file.
- `multi_attachment` holds several files. Set `only_allow_single_entry` to limit it to one file in Tape.

An attachment field has the [common field properties](/docs/api/resource/field/overview#common-properties) and the `settings` below. To read and write the files of a record, see [Attachment field value](/docs/api/resource/field-value/attachment).

```json title="Attachment field object"
{
  "field_id": 2,
  "external_id": "receipts",
  "slug": "receipts",
  "label": "Receipts",
  "type": "file",
  "field_type": "multi_attachment",
  "config": {
    "label": "Receipts",
    "slug": "receipts",
    "external_id": "receipts",
    "description": "Receipts that belong to the invoice.",
    "show_description": true,
    "required": false,
    "always_hidden": false,
    "hidden_if_empty": false,
    "primary": false,
    "settings": {
      "multiple": true,
      "only_allow_single_entry": false
    }
  }
}
```

| Property | Type | Description | Example value |
| :-- | :-- | :-- | :-- |
| `type` | `string` | `"file"` for both attachment field types. | `"file"` |
| `field_type` | `string` | `"single_attachment"` or `"multi_attachment"`. | `"multi_attachment"` |
| `config.settings.multiple` (read-only) | `boolean` | Whether the field holds several files. `false` for `single_attachment`, and for a `multi_attachment` field with `"only_allow_single_entry": true`. | `true` |
| `config.settings.only_allow_single_entry` | `boolean` | `multi_attachment` only, Tape ignores it on `single_attachment`. Whether the Tape app lets the field hold only one file. Record requests through the API aren't checked, see [Rules the Tape app enforces](/docs/api/resource/field/overview#rules-the-tape-app-enforces). Default: `false`. | `false` |

## App creation

Use the [create app endpoint](/docs/api/resource/app#create-an-app) to create attachment fields together with a new app.

<EndpointBadge method="POST" url="https://api.tapeapp.com/v1/app" />

The example creates an invoices app in the workspace with ID `1`. The app gets a `single_attachment` field "Invoice PDF" and a `multi_attachment` field "Receipts". The example leaves out other fields of an invoices app, like "Amount" or "Due date".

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
    "name": "Invoices",
    "item_name": "Invoice",
    "fields": [
      {
        "field_type": "single_attachment",
        "config": {
          "label": "Invoice PDF",
          "description": "The invoice as a PDF file.",
          "required": false
        }
      },
      {
        "field_type": "multi_attachment",
        "config": {
          "label": "Receipts",
          "description": "Receipts that belong to the invoice.",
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
  "name": "Invoices",
  "item_name": "Invoice",
  "fields": [
    {
      "field_type": "single_attachment",
      "config": {
        "label": "Invoice PDF",
        "description": "The invoice as a PDF file.",
        "required": false
      }
    },
    {
      "field_type": "multi_attachment",
      "config": {
        "label": "Receipts",
        "description": "Receipts that belong to the invoice.",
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
  "workspace_name": "Finance",
  "slug": "invoices",
  "external_id": "invoices",
  "name": "Invoices",
  "record_name": "Invoice",
  "item_name": "Invoice",
  "type": "database",
  "position": 0,
  "config": {
    "item_name": "Invoice",
    "name": "Invoices"
  },
  "fields": [
    {
      "field_id": 1,
      "external_id": "invoice_pdf",
      "slug": "invoice_pdf",
      "label": "Invoice PDF",
      "type": "file",
      "field_type": "single_attachment",
      "config": {
        "label": "Invoice PDF",
        "slug": "invoice_pdf",
        "external_id": "invoice_pdf",
        "description": "The invoice as a PDF file.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": true,
        "settings": {
          "multiple": false
        }
      }
    },
    {
      "field_id": 2,
      "external_id": "receipts",
      "slug": "receipts",
      "label": "Receipts",
      "type": "file",
      "field_type": "multi_attachment",
      "config": {
        "label": "Receipts",
        "slug": "receipts",
        "external_id": "receipts",
        "description": "Receipts that belong to the invoice.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": false,
        "settings": {
          "multiple": true,
          "only_allow_single_entry": false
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

- Without `only_allow_single_entry`, a new `multi_attachment` field holds several files.
- Without `primary`, Tape makes the first field of the request the primary field. Here, that's "Invoice PDF".
- A new field with a `description` shows it as help text (`show_description` is `true`). Send `"show_description": false` to hide it.

**Requirements:** `apps:edit`, and a workspace role that may edit apps in the workspace. Works with a personal access token, an OAuth access token or a user API key.

## App update

Use the [update app endpoint](/docs/api/resource/app#update-an-app) to create new attachment fields in an app or to change existing ones.

<EndpointBadge method="PUT" url="https://api.tapeapp.com/v1/app/{appId}" />

The example makes the "Invoice PDF" field (ID `1`) of the invoices app required. It also creates a new `multi_attachment` field "Signed Contract" that holds one file in Tape. The "Receipts" field isn't in the request, so it stays unchanged.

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
          "label": "Invoice PDF",
          "description": "The invoice as a PDF file.",
          "required": true
        }
      },
      {
        "field_type": "multi_attachment",
        "config": {
          "label": "Signed Contract",
          "description": "The contract signed by the customer.",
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
        "label": "Invoice PDF",
        "description": "The invoice as a PDF file.",
        "required": true
      }
    },
    {
      "field_type": "multi_attachment",
      "config": {
        "label": "Signed Contract",
        "description": "The contract signed by the customer.",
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
  "workspace_name": "Finance",
  "slug": "invoices",
  "external_id": "invoices",
  "name": "Invoices",
  "record_name": "Invoice",
  "item_name": "Invoice",
  "type": "database",
  "position": 0,
  "config": {
    "item_name": "Invoice",
    "name": "Invoices"
  },
  "fields": [
    {
      "field_id": 1,
      "external_id": "invoice_pdf",
      "slug": "invoice_pdf",
      "label": "Invoice PDF",
      "type": "file",
      "field_type": "single_attachment",
      "config": {
        "label": "Invoice PDF",
        "slug": "invoice_pdf",
        "external_id": "invoice_pdf",
        "description": "The invoice as a PDF file.",
        "show_description": true,
        "required": true,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": true,
        "settings": {
          "multiple": false
        }
      }
    },
    {
      "field_id": 2,
      "external_id": "receipts",
      "slug": "receipts",
      "label": "Receipts",
      "type": "file",
      "field_type": "multi_attachment",
      "config": {
        "label": "Receipts",
        "slug": "receipts",
        "external_id": "receipts",
        "description": "Receipts that belong to the invoice.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": false,
        "settings": {
          "multiple": true,
          "only_allow_single_entry": false
        }
      }
    },
    {
      "field_id": 3,
      "external_id": "signed_contract",
      "slug": "signed_contract",
      "label": "Signed Contract",
      "type": "file",
      "field_type": "multi_attachment",
      "config": {
        "label": "Signed Contract",
        "slug": "signed_contract",
        "external_id": "signed_contract",
        "description": "The contract signed by the customer.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": false,
        "settings": {
          "multiple": false,
          "only_allow_single_entry": true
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
- A `multi_attachment` field limited to one entry returns `"multiple": false`.
- Without `only_allow_single_entry`, the setting stays as it is. It changes only what users can do in Tape. Files that a record already holds stay.
- Send `required`, `always_hidden` and `hidden_if_empty` with every field you update. Tape sets left-out switches to `false`. Without `description` and `show_description`, the help text stays as it is. See [Create and update fields](/docs/api/resource/field/overview#create-and-update-fields).
- Fields that aren't in the request stay unchanged.

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

- Every field you update needs `config.label`, even if the label stays the same. Without it, Tape rejects the request with `400` and `input_validation`. The message reads, for example, `Invalid input: data/fields/0/config must have required property 'label'`.

## Next steps

- [Attachment field value](/docs/api/resource/field-value/attachment): read and write the files of a record.
- [File](/docs/api/resource/file): upload files before you attach them to a record.
- [Image field](/docs/api/resource/field/image): a field that holds only images.
- [Field](/docs/api/resource/field/overview): the properties all field types share.
- [App](/docs/api/resource/app): create, update and delete apps with their fields.
- [Capabilities](/docs/api/capabilities): what `apps:edit` allows.
