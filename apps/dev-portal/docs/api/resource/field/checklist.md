---
id: checklist
title: Checklist field
sidebar_label: Checklist
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';

Use a checklist field to keep a list of tasks in a record, each with its own assignee, due date and priority.

Tape has one checklist field type. `checklist` is the **Task list** field.

A checklist field has the [common field properties](/docs/api/resource/field/overview#common-properties) and the `settings` below. To read and write the tasks of a record, see [Checklist field value](/docs/api/resource/field-value/checklist).

```json title="Checklist field object"
{
  "field_id": 1,
  "external_id": "onboarding_tasks",
  "slug": "onboarding_tasks",
  "label": "Onboarding Tasks",
  "type": "checklist",
  "field_type": "checklist",
  "config": {
    "label": "Onboarding Tasks",
    "slug": "onboarding_tasks",
    "external_id": "onboarding_tasks",
    "description": "Everything to prepare before the first day.",
    "show_description": true,
    "required": false,
    "always_hidden": false,
    "hidden_if_empty": false,
    "primary": true,
    "settings": {
      "show_in_focus": true,
      "show_completed": false,
      "default_value": {
        "priority": "medium",
        "due_date": {
          "type": "relative_to_today",
          "start_offset": { "amount": 7, "unit": "day" }
        },
        "assignee": { "type": "created_by" }
      }
    }
  }
}
```

| Property | Type | Description | Example value |
| :-- | :-- | :-- | :-- |
| `type` | `string` | `"checklist"`. | `"checklist"` |
| `field_type` | `string` | `"checklist"`. | `"checklist"` |
| `config.settings.show_in_focus` | `boolean` | Shows the tasks of this field in the **Focus** of their assignees. Default: `true`. | `true` |
| `config.settings.show_completed` | `boolean` | Older setting that only Classic uses, the record experience before Tape 2.0. With `false`, completed tasks stay hidden there until someone shows them. Everywhere else, the display settings of the task list decide, and without any, completed tasks are hidden. To set them through the API, use `checklist_display` of the field block, see [Style keys of a field block](/docs/api/resource/block#style-keys-of-a-field-block). Default: `true`. | `false` |
| `config.settings.default_value` | `object` | What a new task is filled with when someone adds it in Tape, or `null`. See [Task default](#task-default). | |

### Task default

`default_value` applies to each task someone adds in Tape, not to the record. Classic doesn't fill new tasks with it. A new record starts with an empty checklist. Every property is optional, and responses leave out the ones that aren't set.

| Property | Type | Description |
| :-- | :-- | :-- |
| `title` | `string` | The title a new task starts with. A title that is too long returns `400`. |
| `description` | `string` | The description a new task starts with. A description that is too long returns `400`. |
| `completed` | `boolean` | Whether a new task starts as completed. `true` has an effect only when the task list shows completed tasks. When it hides them, a new task starts as open. |
| `priority` | `string` | `"low"`, `"medium"`, `"high"` or `"urgent"`. |
| `due_date` | `object` | A [date default value](/docs/api/resource/field/overview#date-default-value) for a single date: `exact`, `relative_to_today` or `relative_to_now`, without `end` or `end_offset`. A relative date counts from the day or moment someone adds the task, not from the creation of the record. |
| `assignee` | `object` | `{ "type": "user", "user_id": 12 }` for a user of your organization, or `{ "type": "created_by" }` for the user who creates the record. |

## App creation

Use the [create app endpoint](/docs/api/resource/app#create-an-app) to create a checklist field together with a new app.

<EndpointBadge method="POST" url="https://api.tapeapp.com/v1/app" />

The example creates an onboarding app for new hires in the workspace with ID `1`. The app gets a `checklist` field "Onboarding Tasks" that hides completed tasks in Classic. A new task gets medium priority, is due one week later and is assigned to the creator of the record. The example leaves out other fields of an onboarding app, like "Name" or "Start Date".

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
    "name": "Onboarding",
    "item_name": "New Hire",
    "fields": [
      {
        "field_type": "checklist",
        "config": {
          "label": "Onboarding Tasks",
          "description": "Everything to prepare before the first day.",
          "required": false,
          "settings": {
            "show_in_focus": true,
            "show_completed": false,
            "default_value": {
              "priority": "medium",
              "due_date": {
                "type": "relative_to_today",
                "start_offset": { "amount": 7, "unit": "day" }
              },
              "assignee": { "type": "created_by" }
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
  "workspace_id": 1,
  "name": "Onboarding",
  "item_name": "New Hire",
  "fields": [
    {
      "field_type": "checklist",
      "config": {
        "label": "Onboarding Tasks",
        "description": "Everything to prepare before the first day.",
        "required": false,
        "settings": {
          "show_in_focus": true,
          "show_completed": false,
          "default_value": {
            "priority": "medium",
            "due_date": {
              "type": "relative_to_today",
              "start_offset": { "amount": 7, "unit": "day" }
            },
            "assignee": { "type": "created_by" }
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
  "workspace_name": "People",
  "slug": "onboarding",
  "external_id": "onboarding",
  "name": "Onboarding",
  "record_name": "New Hire",
  "item_name": "New Hire",
  "type": "database",
  "position": 0,
  "config": {
    "item_name": "New Hire",
    "name": "Onboarding"
  },
  "fields": [
    {
      "field_id": 1,
      "external_id": "onboarding_tasks",
      "slug": "onboarding_tasks",
      "label": "Onboarding Tasks",
      "type": "checklist",
      "field_type": "checklist",
      "config": {
        "label": "Onboarding Tasks",
        "slug": "onboarding_tasks",
        "external_id": "onboarding_tasks",
        "description": "Everything to prepare before the first day.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": true,
        "settings": {
          "show_in_focus": true,
          "show_completed": false,
          "default_value": {
            "priority": "medium",
            "due_date": {
              "type": "relative_to_today",
              "start_offset": { "amount": 7, "unit": "day" }
            },
            "assignee": { "type": "created_by" }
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

- Without `show_in_focus`, a new field shows its tasks in **Focus**. Without `show_completed`, it shows completed tasks in Classic.
- `default_value` fills tasks that people add in Tape. Tasks you create through the API keep exactly the values you send.
- Without `primary`, Tape makes the first field of the request the primary field. Here, that's "Onboarding Tasks".
- A new field with a `description` shows it as help text (`show_description` is `true`). Send `"show_description": false` to hide it.

**Requirements:** `apps:edit`, and a workspace role that may edit apps in the workspace. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

- A `priority` other than `"low"`, `"medium"`, `"high"` or `"urgent"` returns `400`.
- An `assignee` with a `user_id` that doesn't belong to your organization returns `400`.
- A `due_date` with `end` or `end_offset` returns `400`.

## App update

Use the [update app endpoint](/docs/api/resource/app#update-an-app) to create new checklist fields in an app or to change existing ones.

<EndpointBadge method="PUT" url="https://api.tapeapp.com/v1/app/{appId}" />

The example sets `show_in_focus` of the "Onboarding Tasks" field (ID `1`) to `false`. The tasks of this field no longer appear in the **Focus** of their assignees.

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
          "label": "Onboarding Tasks",
          "description": "Everything to prepare before the first day.",
          "required": false,
          "settings": {
            "show_in_focus": false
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
        "label": "Onboarding Tasks",
        "description": "Everything to prepare before the first day.",
        "required": false,
        "settings": {
          "show_in_focus": false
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
  "workspace_name": "People",
  "slug": "onboarding",
  "external_id": "onboarding",
  "name": "Onboarding",
  "record_name": "New Hire",
  "item_name": "New Hire",
  "type": "database",
  "position": 0,
  "config": {
    "item_name": "New Hire",
    "name": "Onboarding"
  },
  "fields": [
    {
      "field_id": 1,
      "external_id": "onboarding_tasks",
      "slug": "onboarding_tasks",
      "label": "Onboarding Tasks",
      "type": "checklist",
      "field_type": "checklist",
      "config": {
        "label": "Onboarding Tasks",
        "slug": "onboarding_tasks",
        "external_id": "onboarding_tasks",
        "description": "Everything to prepare before the first day.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": true,
        "settings": {
          "show_in_focus": false,
          "show_completed": false,
          "default_value": {
            "priority": "medium",
            "due_date": {
              "type": "relative_to_today",
              "start_offset": { "amount": 7, "unit": "day" }
            },
            "assignee": { "type": "created_by" }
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
- Settings you leave out stay as they are. Here, `show_completed` and `default_value` stay.
- Sending `default_value` replaces the whole task default. Properties you leave out are no longer filled. Send `null` to remove it.
- Send `required`, `always_hidden` and `hidden_if_empty` with every field you update. Tape sets left-out switches to `false`. Without `description` and `show_description`, the help text stays as it is. See [Create and update fields](/docs/api/resource/field/overview#create-and-update-fields).
- Fields that aren't in the request stay unchanged.

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

- Every field you update needs `config.label`, even if the label stays the same. Without it, Tape rejects the request with `400` and `input_validation`. The message reads, for example, `Invalid input: data/fields/0/config must have required property 'label'`.

## Next steps

- [Checklist field value](/docs/api/resource/field-value/checklist): read and write the tasks of a record.
- [Status field](/docs/api/resource/field/status): track whether the whole record is done.
- [Field](/docs/api/resource/field/overview): the properties all field types share.
- [App](/docs/api/resource/app): create, update and delete apps with their fields.
- [Capabilities](/docs/api/capabilities): what `apps:edit` allows.
