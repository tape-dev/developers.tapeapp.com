# Field

> Use fields to define the structure of the records of a database app.

Use fields to define the structure of the records of a database app.

A field belongs to one app. A field is the definition, with its name, type and settings. A field value is what one record holds for that field, see [Field value](https://developers.tapeapp.com/docs/api/resource/field-value/overview).

A "Contacts" app could have the fields "First Name" (**Single line text**), "Last Name" (**Single line text**) and "Phone" (**Phone**). Every record then has values for these fields.

You create, update and delete fields through the app endpoints, see [Create and update fields](#create-and-update-fields). Responses that return a full app also return its fields.

The API reads and writes most settings of the field types in Tape, such as default values, number formats and colors, date formats, custom labels and field icons. The page of each field type lists its settings. Field access, and the search filters and the record template of a relation field, aren't part of the API. Set them in Tape.

*Field object*

```json
{
  "field_id": 2,
  "external_id": "notes",
  "slug": "notes",
  "label": "Notes",
  "type": "text",
  "field_type": "multi_text",
  "config": {
    "label": "Notes",
    "slug": "notes",
    "external_id": "notes",
    "description": "Notes about the contact.",
    "show_description": true,
    "required": false,
    "always_hidden": false,
    "hidden_if_empty": false,
    "primary": false,
    "icon": {
      "type": "graphic",
      "id": "contacts"
    },
    "settings": {
      "formatted": true,
      "format": "html",
      "default_value": null
    }
  }
}
```

## Common properties

All field types share these properties:

| Property | Type | Description | Example value |
| --- | --- | --- | --- |
| `field_id` | `number` | ID of the field. | `2` |
| `slug` | `string` | Identifier of the field within its app. Tape creates it from the label when you create the field. Renaming the field keeps the slug. Use the field ID or the slug as the key of a field value in record requests. Records return the slug as `external_id`. | `"notes"` |
| `external_id` | `string` | Deprecated. Same as `slug`, kept for backwards compatibility. Use `slug`. | `"notes"` |
| `label` | `string` | Name of the field in Tape. | `"Notes"` |
| `type` | `string` | Kind of data the field holds. See [Field type](#field-type). | `"text"` |
| `field_type` | `string` | Exact type of the field. See [Field type](#field-type). | `"multi_text"` |
| `config.label` | `string` | Name of the field. Required when you create or update a field. | `"Notes"` |
| `config.slug` | `string` | Same as `slug`. | `"notes"` |
| `config.external_id` | `string` | Deprecated. Same as `slug`, kept for backwards compatibility. Use `slug`. | `"notes"` |
| `config.description` | `string` | Help text of the field. | `"Notes about the contact."` |
| `config.show_description` | `boolean` | Whether Tape shows the `description` as help text inside the record. See [Create and update fields](#create-and-update-fields). | `true` |
| `config.required` | `boolean` | Whether a record needs a value for this field. You can still clear `single_text`, `number`, relation, checklist, email, link and phone fields in an update. | `false` |
| `config.hidden_if_empty` | `boolean` | Whether Tape hides the field inside the record when it has no value. | `false` |
| `config.always_hidden` | `boolean` | Whether Tape hides the field inside the record, even when it has a value. | `false` |
| `config.primary` | `boolean` | Whether the field is the primary field of the app. The value of the primary field names a record wherever Tape refers to it. Any field type can be the primary field. An app has at most one primary field, and some apps have none. | `false` |
| `config.icon` | `object` | Icon of the field. Missing when the field has no icon or uses an uploaded image. See [Field icon](#field-icon). | `{ "type": "graphic", "id": "contacts" }` |
| `config.settings` | `object` | Settings of the field type. The structure depends on `field_type`. See the page of each field type. | `{ "formatted": true, "format": "html", "default_value": null }` |

## Field type

Each field has a `field_type` and a `type`. The `field_type` is the exact type of the field. The `type` is the kind of data it holds, so several field types share one `type`.

For field types that can hold one value or several values, the prefix of the `field_type` says which. `single_category` holds one option, `multi_category` holds several.

A `single_category` field value never has more than one option. In Tape, you can switch a field from `single_category` to `multi_category`, which converts the field and all its values. The API can't change the type of a field. It ignores a `field_type` you send for an existing field.

A `multi_user`, `multi_attachment`, `multi_image` or `multi_relation` field can also be limited to one entry with `only_allow_single_entry`. Its `config.settings.multiple` then reads `false`. `multiple` says how many entries the field takes in Tape, whatever its `field_type`.

| `field_type` | Field in Tape | `type` |
| --- | --- | --- |
| [`single_text`](https://developers.tapeapp.com/docs/api/resource/field/text) | **Single line text** | `text` |
| [`multi_text`](https://developers.tapeapp.com/docs/api/resource/field/text) | **Multi line text** | `text` |
| [`single_category`](https://developers.tapeapp.com/docs/api/resource/field/category) | **Single select** | `category` |
| [`multi_category`](https://developers.tapeapp.com/docs/api/resource/field/category) | **Multiple select** | `category` |
| [`status`](https://developers.tapeapp.com/docs/api/resource/field/status) | **Status** | `category` |
| [`single_date`](https://developers.tapeapp.com/docs/api/resource/field/date) | **Date** | `date` |
| [`range_date`](https://developers.tapeapp.com/docs/api/resource/field/date) | **Date** with an end date | `date` |
| [`number`](https://developers.tapeapp.com/docs/api/resource/field/number) | **Number** | `number` |
| [`calculation`](https://developers.tapeapp.com/docs/api/resource/field/calculation) | **Calculation** | `calculation` |
| [`single_relation`](https://developers.tapeapp.com/docs/api/resource/field/relation) | **Relation** to one record | `app` |
| [`multi_relation`](https://developers.tapeapp.com/docs/api/resource/field/relation) | **Relation** to several records | `app` |
| [`single_user`](https://developers.tapeapp.com/docs/api/resource/field/user) | **Member**, one member | `contact` |
| [`multi_user`](https://developers.tapeapp.com/docs/api/resource/field/user) | **Member**, several members | `contact` |
| [`single_attachment`](https://developers.tapeapp.com/docs/api/resource/field/attachment) | **Files**, one file | `file` |
| [`multi_attachment`](https://developers.tapeapp.com/docs/api/resource/field/attachment) | **Files**, several files | `file` |
| [`multi_image`](https://developers.tapeapp.com/docs/api/resource/field/image) | **Image** | `file` |
| [`multi_email`](https://developers.tapeapp.com/docs/api/resource/field/email) | **Email** | `email` |
| [`multi_phone`](https://developers.tapeapp.com/docs/api/resource/field/phone) | **Phone** | `phone` |
| [`multi_link`](https://developers.tapeapp.com/docs/api/resource/field/link) | **Link** | `embed` |
| [`checklist`](https://developers.tapeapp.com/docs/api/resource/field/checklist) | **Task list** | `checklist` |
| [`single_location`](https://developers.tapeapp.com/docs/api/resource/field/location) | **Location** | `location` |
| [`unique_id`](https://developers.tapeapp.com/docs/api/resource/field/unique-id) | **Unique ID** | `unique_id` |
| [`created_on`](https://developers.tapeapp.com/docs/api/resource/field/missing-types) | **Created on** | `created_at` |
| [`created_by`](https://developers.tapeapp.com/docs/api/resource/field/missing-types) | **Created by** | `created_by` |
| [`last_modified_on`](https://developers.tapeapp.com/docs/api/resource/field/missing-types) | **Last edited on** | `last_modified_at` |
| [`last_modified_by`](https://developers.tapeapp.com/docs/api/resource/field/missing-types) | **Last edited by** | `last_modified_by` |

When you create a field, send one of these values as `field_type`. Tape rejects any other value with `400`.

Tape fills `calculation`, `unique_id`, `created_on`, `created_by`, `last_modified_on` and `last_modified_by` fields. You can create and configure these fields, but you can't write their values.

### Podio field types

Find the Tape field type for each Podio field type. The Podio `external_id` of a field is the `slug` in Tape.

| Podio field type | Tape `field_type` | Note |
| --- | --- | --- |
| `text` | [`single_text`, `multi_text`](https://developers.tapeapp.com/docs/api/resource/field/text) | `multi_text` holds rich text (HTML). |
| `number` | [`number`](https://developers.tapeapp.com/docs/api/resource/field/number) |  |
| `money` | [`number`](https://developers.tapeapp.com/docs/api/resource/field/number) | No money type. The currency is the field's `prefix` or `suffix`, not part of the value. Set `number_format` to `"currency"`. |
| `duration` | [`number`](https://developers.tapeapp.com/docs/api/resource/field/number) | No duration type. Store the duration as a number, for example in seconds. |
| `progress` | [`number`](https://developers.tapeapp.com/docs/api/resource/field/number) | No progress type. Store a fraction from 0 to 1 with `number_format` `"percent"` and `decimals` `2` or higher, or `null`. |
| `category` | [`single_category`, `multi_category`](https://developers.tapeapp.com/docs/api/resource/field/category), [`status`](https://developers.tapeapp.com/docs/api/resource/field/status) |  |
| `date` | [`single_date`, `range_date`](https://developers.tapeapp.com/docs/api/resource/field/date) |  |
| `contact` | [`single_user`, `multi_user`](https://developers.tapeapp.com/docs/api/resource/field/user) | Users of your organization only, guests included. Keep external contacts without a Tape account as records and link them with a relation field. |
| `app` (app reference) | [`single_relation`, `multi_relation`](https://developers.tapeapp.com/docs/api/resource/field/relation) |  |
| `image` | [`multi_image`](https://developers.tapeapp.com/docs/api/resource/field/image) |  |
| `embed` | [`multi_link`](https://developers.tapeapp.com/docs/api/resource/field/link) |  |
| `location` | [`single_location`](https://developers.tapeapp.com/docs/api/resource/field/location) |  |
| `calculation` | [`calculation`](https://developers.tapeapp.com/docs/api/resource/field/calculation) | Read-only. |
| `phone` (`tel`) | [`multi_phone`](https://developers.tapeapp.com/docs/api/resource/field/phone) |  |
| `email` | [`multi_email`](https://developers.tapeapp.com/docs/api/resource/field/email) |  |
| Files of an item | [`single_attachment`, `multi_attachment`](https://developers.tapeapp.com/docs/api/resource/field/attachment) | A record has no file list of its own. Add an attachment field. |

The `type` keeps the Podio names `app`, `contact` and `embed`. The types `status`, `checklist`, `unique_id` and the fields for creation and last edit are new in Tape.

## Field icon

Every field type can have an icon. Send it in `config.icon` as an [icon object](https://developers.tapeapp.com/docs/api/resource/icon). That is a graphic icon `{ "type": "graphic", "id": "contacts" }`, optionally with a `color`, or an emoji icon `{ "type": "emoji", "emoji": "..." }`. Tape also accepts an emoji or the ID of a graphic icon as a plain string.

-   On create, a field without `icon` has no icon.
-   On update, leaving out `icon` keeps the icon. Send `null` to remove it.
-   A field with an uploaded image as its icon returns no `icon`. You can't set an uploaded image through the API.
-   A graphic icon ID Tape doesn't support returns `400`.

## Default values

Most field types have a `default_value` in `config.settings`. It's the value a field starts with when someone creates a record **in the Tape app**. A record that you create through the API, or through the Tape MCP Server, gets exactly the values you send and no default values.

The shape of `default_value` depends on the field type, and the page of each field type describes it. Date and user fields share these shapes.

### Date default value

Used by `single_date` and `range_date` fields and by the `due_date` of a checklist default. `default_value` is `null` or one of these objects:

| `type` | Properties | Meaning |
| --- | --- | --- |
| `"exact"` | `start`, `end` (`range_date` only, optional) | A fixed date. Send `YYYY-MM-DD` for a day or `YYYY-MM-DD HH:mm:ss` for a date with a time. Tape reads a time in your timezone. `start` and `end` both have a time or both have none, and `end` is on or after `start`. Responses add `start_utc` and `end_utc` for values with a time. |
| `"relative_to_today"` | `start_offset`, `end_offset` (`range_date` only, optional) | A day counted from the day the record is created. `{ "amount": 0, "unit": "day" }` is today. |
| `"relative_to_now"` | `offset` (optional) | A date and time counted from the moment the record is created. Without `offset`, it's now. |

An offset is `{ "amount": <whole number>, "unit": "day" | "week" | "month" }`. A negative `amount` counts backwards. An `amount` that is too large returns `400`.

*Date default value*

```json
{
  "type": "relative_to_today",
  "start_offset": { "amount": 7, "unit": "day" }
}
```

### User default value

Used by `single_user` and `multi_user` fields. `default_value` is a list of entries. A `single_user` field takes at most one entry. Send `null` or `[]` to remove the default. The same entry twice returns `400`.

| Entry | Meaning |
| --- | --- |
| `{ "type": "user", "user_id": 12 }` | One user of your organization. |
| `{ "type": "user_group", "user_group_id": 3 }` | Every member of a user group of your organization. |
| `{ "type": "workspace_members" }` | Every member of the app's workspace. |
| `{ "type": "workspace_admins" }` | Every admin of the app's workspace. |
| `{ "type": "created_by" }` | The user who creates the record. |

## Rules the Tape app enforces

The Tape app checks two settings when a person enters a value, `only_allow_single_entry` and `disallow_negative_values` (number). Record requests through the API don't check them. If your integration writes records, respect these rules yourself.

## Shared setting values

| Setting | Values |
| --- | --- |
| `sorting` | `"custom"` keeps the order you defined, `"alphabetical"` sorts A to Z, `"alphabetical_reverse"` sorts Z to A. Category and status fields sort their options, relation fields sort their linked apps by name. |
| `date_format` | `"full"`, `"long"`, `"short"`, `"numeric"` or `"relative"` (relative to today). A field without `date_format` uses Tape's default format. A field that still uses an older display returns `"visual"`. You can't set `"visual"`, but sending it back changes nothing, so you can send a field you read back unchanged. Send `null` to go back to the default format. |

## Create and update fields

Use the [create app endpoint](https://developers.tapeapp.com/docs/api/resource/app#create-an-app) to create fields together with a new app. Use the [update app endpoint](https://developers.tapeapp.com/docs/api/resource/app#update-an-app) to create new fields in an app, change existing fields or delete fields with `fields_to_delete`. The page of each field type has a full example.

Find the workspace ID, the app ID and the field IDs in the [Developer view of the app](https://developers.tapeapp.com/docs/api/resource/app#find-app-and-field-ids).

To change the order of the fields, use [Update an app's field order](https://developers.tapeapp.com/docs/api/resource/app#update-an-apps-field-order).

**General behavior**

-   A field with `field_id` updates that field. A field without `field_id` creates a new field and needs a `field_type`.
-   If no field with the `field_id` exists, Tape creates a new field when you also send a `field_type`, and returns `400` when you don't. The `field_id` of a field in another app returns `400`, also with a `field_type`. To create a field, leave out `field_id`.
-   Every field you update needs `config.label`, even if the label stays the same.
-   Send `required`, `always_hidden` and `hidden_if_empty` with every field update. Tape sets the ones you leave out to `false`. A **Status** field is the exception: without `required`, it stays required.
-   `show_description` works the same for every field type. On create, without `show_description`, Tape shows the help text if the field has a `description`. On update, `show_description` sets it. Without it, a `description` you send shows the help text, and without both, the setting stays as it is. You can't remove a `description` through the API. Send `"show_description": false` to hide it.
-   Settings you leave out of `config.settings` in an update keep their values. Some field types have exceptions, which their pages list.
-   A setting that holds a list, such as `default_value`, `custom_labels` or the color `rules` of a number field, is replaced as a whole when you send it. Leave it out to keep it. The `options` of category and status fields are the exception. Options you leave out stay.
-   Tape ignores unknown keys in `config.settings`.
-   To change one property, read the field first with [Retrieve a single app](https://developers.tapeapp.com/docs/api/resource/app#retrieve-a-single-app) and send back what you keep. You can send the `config` of a field you read back to Tape. It ignores read-only properties.
-   Without `primary`, Tape makes the first field of a new app the primary field. It skips `unique_id`, `created_on`, `created_by`, `last_modified_on` and `last_modified_by` fields, unless the request has only fields of these types. Adding fields to an app that has fields leaves its primary field unchanged.
-   Set `primary` to `true` to make a field the primary field. The field that was the primary field before loses the role. In a field update, leaving out `primary` keeps the primary field as it is.
-   Fields that aren't in the request stay unchanged.
-   You can't create a `calculation` field together with a new app. The request returns `400`. Add the field afterwards with [Update an app](https://developers.tapeapp.com/docs/api/resource/app#update-an-app).
-   An app can have only one `status` field. A second one returns `400`.

**Requirements:** `apps:edit`. Creating an app needs a workspace role that may edit apps in the workspace, updating one needs **Full access** to the app. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

-   A field update without `config.label` returns `400` with `input_validation` and a message such as `Invalid input: data/fields/0/config must have required property 'label'`.
-   A field update without `config` returns `400` with `validation`.
-   A request that sets `primary` to `true` on more than one field returns `400`.
-   A field update that sets `primary` to `false` on the primary field, without a new primary field, returns `400`. An app with a primary field keeps one.
-   A setting with a value of the wrong type, or outside its allowed values, returns `400`. The message names the setting, for example `settings.number_format needs to be one of number, percent, currency, compact.`
-   A setting that refers to something that doesn't fit returns `400`. Examples are a user or user group outside your organization, an option of another field, a record outside the linked apps, or a field of another app.

## Next steps

[

Text field

an example of a field type with all endpoints.

](https://developers.tapeapp.com/docs/api/resource/field/text)[

Field value

read and write the values of fields in a record.

](https://developers.tapeapp.com/docs/api/resource/field-value/overview)[

App

create, update and delete apps with their fields.

](https://developers.tapeapp.com/docs/api/resource/app)[

Icon

the icon object of apps, workspaces, fields and options.

](https://developers.tapeapp.com/docs/api/resource/icon)[

Capabilities

what `apps:edit` allows.

](https://developers.tapeapp.com/docs/api/capabilities)
