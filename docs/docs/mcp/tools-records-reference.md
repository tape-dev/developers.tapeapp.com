# Create and update records: technical reference

> Details, example prompts and limits for the create and update records tools of the Tape MCP Server.

Find details, example prompts and limits for the tools on [Create and update records](https://developers.tapeapp.com/docs/mcp/tools-records).

## Create records

`tape-create-records`

Creates one or more records in a database app, up to 10 per call. Tape creates the records published, and everyone who can see the database sees them right away. There is no draft state here. The tool needs `apps:read` and `records:edit`.

| Argument | Required | Description |
| --- | --- | --- |
| `app_id` | Yes | The database app to create the records in, from `tape-get-apps` or `tape-search`. |
| `records` | Yes | One field map per record, keyed by field slug or numeric field ID. A field you omit stays empty. |
| `silent` | No | `true` sends no notifications for the change, in Tape, by push or by email. Default `false`. |
| `no_webhook` | No | `true` keeps the app's webhooks from seeing the change. Default `false`. |
| `no_workflow` | No | `true` triggers no automations. Default `false`. |

```json
{
  "app_id": 90240,
  "records": [
    { "title": "Website relaunch", "status": "Open", "budget": 12000, "due_date": "2027-01-15" },
    { "title": "CRM rollout", "status": "Open", "budget": 8000 }
  ]
}
```

A value is a string, a number, an object, a list or `null`, never a boolean. The value each field type takes is in `tape://docs/field-value-spec`, or `tape-fetch` with `type: "field_value_spec"`. Slugs, required fields, options and units come from `tape-fetch` with `type: "app"`.

The result has `created_count`, `field_schema` and `records`. Each record has the same shape as a row of `tape-query-records`, with `record_id`, `record_url` and its field values. `field_schema` describes each field that appears in them once. This is the first record of the result above, shortened:

```json
{
  "created_count": 2,
  "field_schema": {
    "965006": { "external_id": "status", "field_type": "status", "type": "category", "label": "Status" },
    "965010": { "external_id": "due_date", "field_type": "single_date", "type": "date", "label": "Due date" }
  },
  "records": [
    {
      "record_id": 180528192,
      "app_id": 90240,
      "app_record_id": 1,
      "record_url": "https://tapeapp.com/acme/record/180528192",
      "title": "Website relaunch",
      "created_on": "2026-12-19 17:09:26",
      "created_on_utc": "2026-12-19 16:09:26",
      "comment_count": 0,
      "fields": [
        {
          "field_id": 965006,
          "values": [{ "value": { "id": 87430, "text": "Open", "color": "6E7174", "means_completed": false } }]
        },
        {
          "field_id": 965010,
          "values": [{ "start": "2027-01-15 00:00:00", "start_date": "2027-01-15", "start_time": null, "start_utc": "2027-01-15 00:00:00", "start_date_utc": "2027-01-15", "start_time_utc": null }]
        }
      ]
    }
  ]
}
```

**Example prompts:**

-   "Add a record for the call I had with Meyer GmbH today"
-   "Create three tasks from these bullet points"
-   "Log this invoice in the accounting database"

**Good to know:**

-   **Not idempotent, and there is no undo.** The tool carries `destructiveHint: false`, because it adds records and overwrites nothing. No tool removes a record. Calling it twice creates two sets of records. After a failure or timeout, check with `tape-search` or `tape-query-records` before you retry. If you find none, the assistant asks you, because a create-only permission can hide the records you created.
-   **Confirm the app first.** A record created in the wrong app stays there.
-   **Every record is checked before anything is written.** A refusal means no records were created, not some of them.
-   **For more records than one call takes, the assistant asks you first.** The [rate limit](https://developers.tapeapp.com/docs/mcp/rate-limits) is per user and shared with your other tokens and connected apps.
-   **Every required field needs a value on every record.** A status field is always required. If a value is missing, Tape refuses the whole call and creates no records. Read the app with `tape-fetch` and `type: "app"` before the first write to it.
-   **A field's default value doesn't apply here.** It fills in only when a person creates a record in the Tape app. A field you don't send stays empty.
-   **By default, a created record notifies, fires webhooks and triggers automations**, like one created by hand. Set `silent` only when you asked for a quiet bulk change, because a silent change looks like a bug to whoever finds it. Set `no_webhook` and `no_workflow` only on explicit instruction. Without automations, a record can end up in a state the organization's rules would never produce.

## Update a record

`tape-update-record`

Changes field values on one existing record. This is a partial update. Fields you name change, fields you don't name keep their value, and `null` clears a field. The tool needs `records:read` and `records:edit`, plus `apps:read` in one case described below. It carries `destructiveHint: true`.

| Argument | Required | Description |
| --- | --- | --- |
| `record_id` | Yes | The record's global `record_id`, from `tape-search`, `tape-query-records` or `tape-fetch`. The `app_record_id` shown in Tape as #42 would address the wrong record. |
| `fields` | Yes | The fields to change, as a map keyed by field slug (`external_id`) or numeric field ID. `null` clears a field. |
| `silent`, `no_webhook`, `no_workflow` | No | As on `tape-create-records`. Default `false`. |

```json
{
  "record_id": 180528193,
  "fields": { "status": "Done", "owners": ["Juliet Adams"] }
}
```

The result has `field_schema` and the record as it stands after the write. Check its `fields` to confirm what landed. This example is shortened and leaves out `field_schema`.

```json
{
  "record": {
    "record_id": 180528193,
    "app_id": 90240,
    "title": "CRM rollout",
    "last_modified_on_utc": "2026-12-19 16:09:31",
    "fields": [
      {
        "field_id": 965006,
        "values": [{ "value": { "id": 87431, "text": "Done", "color": "6E7174", "means_completed": true } }]
      },
      {
        "field_id": 965008,
        "values": [{ "value": { "user_id": 503867, "name": "Juliet Adams", "email": "juliet.adams@acme.com", "type": "user" } }]
      }
    ]
  }
}
```

**Example prompts:**

-   "Set this deal to Won"
-   "Add Juliet as a second assignee on this task"
-   "Clear the due date on record 4711"
-   "Correct the spelling of the company name"

**Good to know:**

-   **It isn't idempotent.** A change can fire automations and webhooks again on every call.
-   **Any field that holds a list of entries is replaced as a whole.** What you send becomes the entire value, and everything you leave out is deleted. This covers users, categories, relations, attachments, images, phone, email, link and checklists. "Add Juliet as an assignee" means reading the record first and sending the existing assignees back plus Juliet. There is no undo.
-   **A read entry isn't a write value.** A row's `{"field_id", "values"}` entry from a read is refused. Take the slug from the read's `field_schema` and send the value.
-   **A status field can't be cleared.** Every record needs a status.
-   **A write notifies, fires webhooks and triggers automations again**, unless you set the flags. It also updates the record's last modified time.
-   **`apps:read` is needed only to set a field that has no value yet, or when a field key doesn't match.** Only then does the tool read the app's schema. So a token without `apps:read` updates many records successfully and then fails on one. Grant `apps:read` alongside.
-   **A bare link to a record, an app or a dashboard of Tape in a rich text field becomes a badge.** This also applies to `tape-create-records`. Tape stores the link as a link mention, and a later read returns it as `<span class="t5s-link-mention">URL</span>`. To keep a plain link, write it as `<a href="URL">label</a>`. See [Text field value](https://developers.tapeapp.com/docs/api/resource/field-value/text#links-to-records-apps-and-dashboards).
-   **To change an app's fields**, use `tape-update-app`. To add a record, use `tape-create-records`.

## What both tools refuse

Tape would accept most of the following and write nothing, clear the field or drop the value, or it would fail with an unclear error. Both tools refuse them before anything is written.

-   An unknown or misspelled field key. The error lists the writable fields.
-   A field key in the wrong case. Slugs match exactly, and the error suggests the right one, for example "did you mean 'title'?".
-   A read-only field. Calculation, unique ID, created on, created by, last modified on and last modified by fields can't be written.
-   A whole field object copied from a read.
-   An option label the field doesn't have.
-   A list of several options for a single category or status field, which holds one option.
-   Any value, even `null`, for a relation field without referenced apps.
-   A relation target that doesn't exist, is deleted, is a template or a draft, or isn't in one of the field's referenced apps. Whether you can view the target isn't checked.
-   An empty field map.
-   A `single_date` value sent as `{"start_date", "start_time"}` with no other date key. Send the day and time as one string, such as `"2026-08-31 14:00:00"`.
-   A checklist entry with `due_at_date` and `due_at_time` and no other due key. Send the due date and time as one string in `due_at`.
-   An argument the tool doesn't declare.

On `tape-create-records`, most of these errors name the record's position in `records`. An error about a relation target names the field and the target's ID instead.

## Values that need care

-   **Dates.** A date-time without an offset is read in your timezone.
-   **Percent numbers.** A number shown as a percent takes the fraction, so send a quarter as `0.25`.
-   **Labels on email, phone and link fields.** A field with `label_setting` set to `none` drops the `type` you send on an entry.
-   **Field settings.** A write doesn't check `only_allow_single_entry` or `disallow_negative_values`. Honor them yourself.
-   **Default values.** A field's default value is applied only when a person creates a record in the Tape app.
-   **Files.** Write the handle from an upload into an attachment or image field, see [Work with files](https://developers.tapeapp.com/docs/mcp/tools-files-reference). A file already attached to a record needs no upload. Reuse its numeric `file_id`.

## Errors

Both tools answer with the errors described in [Capabilities and errors](https://developers.tapeapp.com/docs/mcp/tools-search-reference#capabilities-and-errors). A refused value names the field, and nothing is written. A wrong case key reads like this:

```text
Error: 'Title' is not a field of app 90240 (Projects): did you mean 'title'? A field slug matches exactly, and Tape drops a key in the wrong case without an error and writes nothing, so this is refused here instead. Nothing was written.
```

## Next steps

[

Create and update records

what the assistant can do with records.

](https://developers.tapeapp.com/docs/mcp/tools-records)[

Query records

read a record before you change it.

](https://developers.tapeapp.com/docs/mcp/tools-search-reference#query-records)[

Work with files

upload a file to attach.

](https://developers.tapeapp.com/docs/mcp/tools-files-reference)[

Security best practices

decide when a write should notify, fire webhooks or trigger automations.

](https://developers.tapeapp.com/docs/mcp/security)
