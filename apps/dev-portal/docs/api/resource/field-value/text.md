---
id: text
title: Text field value
sidebar_label: Text
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';

Use a text field value to read and write the text of a record.

The value of a [text field](/docs/api/resource/field/text) is a `string`. For a `single_text` field, it's plain text. For a `multi_text` field, it's rich text (HTML), unless the field's `config.settings.format` sets another text format.

```json title="Text field value object"
{
  "field_id": 2,
  "external_id": "notes",
  "label": "Notes",
  "type": "text",
  "field_type": "multi_text",
  "values": [
    {
      "value": "<p>Registered <b>10</b> months ago.</p>",
      "unformatted_value": "Registered 10 months ago."
    }
  ]
}
```

| Property | Type | Description | Example value |
| :-- | :-- | :-- | :-- |
| `type` | `string` | `"text"` for both text field types. | `"text"` |
| `field_type` | `string` | `"single_text"` or `"multi_text"`. | `"multi_text"` |
| `values[].value` | `string` | The text. Plain text for `single_text`, rich text (HTML) for `multi_text`. | `"<p>Registered <b>10</b> months ago.</p>"` |
| `values[].unformatted_value` | `string` | `multi_text` only. The text without HTML tags. Tape adds no space or line break where a tag was, so the text of two paragraphs runs together. | `"Registered 10 months ago."` |

Each field in a record response also contains the field's `config`. The examples on this page leave it out.

### Links to records, apps and dashboards

In a `multi_text` value with the text format `html`, a link to a record, an app or a dashboard of Tape can be a link mention. Tape shows a link mention as a badge with the title of what it links to. In the HTML, a link mention is a `span` with the class `t5s-link-mention`, and its text is the URL, as in this value.

```html title="Link mention in a value"
<p>Follow up on <span class="t5s-link-mention">https://tapeapp.com/acme/record/1243</span>.</p>
```

- **When you write a value**, Tape turns every bare URL of a record, an app or a dashboard of Tape into a link mention. This applies to every write through the API, so also to automations and to the [Tape MCP Server](/docs/mcp/overview).
- **A link to a comment thread** of a record also becomes a link mention. Its text stays the URL of the thread, and Tape shows it as a badge of that record.
- **Tape leaves some links as they are.** These are a link (`<a href="…">label</a>`) with its label, a URL in `code`, `pre`, `kbd` or `samp`, a URL of a workspace or of another website, and the text of a `multi_text` field whose text format is `plain`.
- **A punctuation mark right after the URL**, such as the full stop at the end of a sentence, stays outside the link mention.
- **If the link mentions would make the value longer than the field allows**, Tape keeps all URLs of the value as text.
- **When you read a value**, a link mention comes back as the `span` above, also when someone added it in Tape. To find the URLs a value links to, read the text of each `span` with the class `t5s-link-mention`. `unformatted_value` holds the URL as plain text.
- **A link mention you read and write back** stays one link mention.

## Record creation

Use the [create record endpoint](/docs/api/resource/record#create-a-record) to set text values on a new record.

<EndpointBadge method="POST" url="https://api.tapeapp.com/v1/record/app/{app_id}" />

The example sets the "First Name" field (ID `1`, type `single_text`, slug `first_name`) and the "Notes" field (ID `2`, type `multi_text`, slug `notes`).

Use the field IDs and slugs of your app. A renamed field keeps its first slug, see the [Text field](/docs/api/resource/field/text#app-update) example.

<Tabs defaultValue="curl">

<TabItem value="curl" label="cURL">
<ContextCodeBlock language="shell" title='Request'>
{`curl -X POST #BASE_URL/v1/record/app/1 \\
  -H "Authorization: Bearer $TAPE_TOKEN" \\
  -H "Content-Type: application/json" \\
  --data '{
    "fields": {
      "first_name": "Clara Weber",
      "notes": "<p>Registered <b>10</b> months ago.</p>"
    }
  }'
`}
</ContextCodeBlock>
</TabItem>

<TabItem value="json" label="JSON">

```json title="Request"
{
  "fields": {
    "first_name": "Clara Weber",
    "notes": "<p>Registered <b>10</b> months ago.</p>"
  }
}
```

</TabItem>
</Tabs>

```json title="Response"
{
  "record_id": 1,
  "title": "Clara Weber",
  "fields": [
    {
      "field_id": 1,
      "external_id": "first_name",
      "label": "First Name",
      "type": "text",
      "field_type": "single_text",
      "values": [{ "value": "Clara Weber" }]
    },
    {
      "field_id": 2,
      "external_id": "notes",
      "label": "Notes",
      "type": "text",
      "field_type": "multi_text",
      "values": [
        {
          "value": "<p>Registered <b>10</b> months ago.</p>",
          "unformatted_value": "Registered 10 months ago."
        }
      ]
    }
  ]
}
```

**General behavior**

- Use the field ID or the field's slug (returned as `external_id` in records) as the key in `fields`.
- Send the text as a string. Tape also accepts `{ "value": "..." }` or an array with one of these.
- Tape removes spaces at the start and the end of the text.
- In rich text, Tape keeps common formatting tags, such as `<p>`, `<h1>`, `<ul>`, `<strong>`, `<code>` and `<a>`. It removes tags it doesn't support, such as `<table>` and `<img>`, and returns no error. The only attributes it keeps are `class` and `style`, and `href`, `rel` and `target` on a link.
- A `single_text` value holds up to 500 characters, a `multi_text` value with rich text up to 150000 characters. A `multi_text` field with the format `"plain"` takes longer values.
- In a `multi_text` value, a bare URL of a record, an app or a dashboard of Tape becomes a link mention. See [Links to records, apps and dashboards](#links-to-records-apps-and-dashboards).

**Requirements:** `records:edit`. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

- A value that isn't text returns `400` with `validation` and the message `Invalid input for text field with ID …`.
- Text above the length limit returns `400` with `validation`.

See [Errors](/docs/api/errors) for all error codes.

## Record retrieval

Use the [retrieve record endpoint](/docs/api/resource/record#retrieve-a-record) to read the text values of a record.

<EndpointBadge method="GET" url="https://api.tapeapp.com/v1/record/{record_id}" />

<ContextCodeBlock language="shell" title='Request'>
{`curl #BASE_URL/v1/record/1 \\
  -H "Authorization: Bearer $TAPE_TOKEN"`}
</ContextCodeBlock>

```json title='Response'
{
  "record_id": 1,
  "title": "Clara Weber",
  "fields": [
    {
      "field_id": 1,
      "external_id": "first_name",
      "label": "First Name",
      "type": "text",
      "field_type": "single_text",
      "values": [{ "value": "Clara Weber" }]
    },
    {
      "field_id": 2,
      "external_id": "notes",
      "label": "Notes",
      "type": "text",
      "field_type": "multi_text",
      "values": [
        {
          "value": "<p>Registered <b>10</b> months ago.</p>",
          "unformatted_value": "Registered 10 months ago."
        }
      ]
    }
  ]
}
```

**Requirements:** `records:read`. Works with a personal access token, an OAuth access token or a user API key.

## Record update

Use the [update record endpoint](/docs/api/resource/record#update-a-record) to change the text values of a record.

<EndpointBadge method="PUT" url="https://api.tapeapp.com/v1/record/{record_id}" />

The example changes the "First Name" field (slug `first_name`) and the "Notes" field (slug `notes`) of the record with ID `1`.

<Tabs defaultValue="curl">

<TabItem value="curl" label="cURL">
<ContextCodeBlock language="shell" title='Request'>
{`curl -X PUT #BASE_URL/v1/record/1 \\
  -H "Authorization: Bearer $TAPE_TOKEN" \\
  -H "Content-Type: application/json" \\
  --data '{
    "fields": {
      "first_name": "Andrea Lim",
      "notes": "<p>Has <b>not</b> registered yet.</p>"
    }
  }'
`}
</ContextCodeBlock>
</TabItem>

<TabItem value="json" label="JSON">

```json title="Request"
{
  "fields": {
    "first_name": "Andrea Lim",
    "notes": "<p>Has <b>not</b> registered yet.</p>"
  }
}
```

</TabItem>
</Tabs>

```json title="Response"
{
  "record_id": 1,
  "title": "Andrea Lim",
  "fields": [
    {
      "field_id": 1,
      "external_id": "first_name",
      "label": "First Name",
      "type": "text",
      "field_type": "single_text",
      "values": [{ "value": "Andrea Lim" }]
    },
    {
      "field_id": 2,
      "external_id": "notes",
      "label": "Notes",
      "type": "text",
      "field_type": "multi_text",
      "values": [
        {
          "value": "<p>Has <b>not</b> registered yet.</p>",
          "unformatted_value": "Has not registered yet."
        }
      ]
    }
  ]
}
```

**General behavior**

- The new text replaces the old text.
- To clear the field, send `null` or an empty string `""`.
- Tape doesn't stop you from clearing a required `single_text` field through the API. Send a value instead.
- Clearing a required `multi_text` field returns `400`.
- Fields that aren't in the request keep their values.
- A bare URL of a record, an app or a dashboard of Tape becomes a link mention. See [Links to records, apps and dashboards](#links-to-records-apps-and-dashboards).

```json title="Request: clear the field"
{
  "fields": {
    "notes": null
  }
}
```

A cleared field isn't in the `fields` of the response.

The next example writes a bare URL of a record into the "Notes" field. Tape stores it as a link mention, and the full stop stays outside it. See [Links to records, apps and dashboards](#links-to-records-apps-and-dashboards).

<Tabs defaultValue="curl">

<TabItem value="curl" label="cURL">
<ContextCodeBlock language="shell" title='Request'>
{`curl -X PUT #BASE_URL/v1/record/1 \\
  -H "Authorization: Bearer $TAPE_TOKEN" \\
  -H "Content-Type: application/json" \\
  --data '{
    "fields": {
      "notes": "<p>Follow up on https://tapeapp.com/acme/record/1243.</p>"
    }
  }'
`}
</ContextCodeBlock>
</TabItem>

<TabItem value="json" label="JSON">

```json title="Request"
{
  "fields": {
    "notes": "<p>Follow up on https://tapeapp.com/acme/record/1243.</p>"
  }
}
```

</TabItem>
</Tabs>

```json title="Response"
{
  "record_id": 1,
  "title": "Andrea Lim",
  "fields": [
    {
      "field_id": 1,
      "external_id": "first_name",
      "label": "First Name",
      "type": "text",
      "field_type": "single_text",
      "values": [{ "value": "Andrea Lim" }]
    },
    {
      "field_id": 2,
      "external_id": "notes",
      "label": "Notes",
      "type": "text",
      "field_type": "multi_text",
      "values": [
        {
          "value": "<p>Follow up on <span class=\"t5s-link-mention\">https://tapeapp.com/acme/record/1243</span>.</p>",
          "unformatted_value": "Follow up on https://tapeapp.com/acme/record/1243."
        }
      ]
    }
  ]
}
```

**Requirements:** `records:edit`. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

Same errors as under [Record creation](#record-creation).

See [Errors](/docs/api/errors) for all error codes.

## Next steps

- [Text field](/docs/api/resource/field/text): create and change text fields.
- [Field value](/docs/api/resource/field-value/overview): how all field values work.
- [Record](/docs/api/resource/record): create, read, update and delete records.
- [Filter](/docs/api/resource/filter): find records by their text values.
