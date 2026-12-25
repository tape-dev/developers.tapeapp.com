---
id: user
title: User field
sidebar_label: User
---

import EndpointBadge from '@site/src/components/endpoint-badge/endpoint-badge.component'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ContextCodeBlock from '@site/src/components/context-code-block/context-code-block.component';

Use a user field to assign users of your organization to a record.

Tape has two user field types. Both are the **Member** field in Tape:

- `single_user` holds one user.
- `multi_user` holds several users. Set `only_allow_single_entry` to limit it to one user in Tape.

A user field has the [common field properties](/docs/api/resource/field/overview#common-properties) and `settings` for default users, notifications and Focus. To read and write the users of a record, see [User field value](/docs/api/resource/field-value/user).

```json title="User field object"
{
  "field_id": 2,
  "external_id": "participants",
  "slug": "participants",
  "label": "Participants",
  "type": "contact",
  "field_type": "multi_user",
  "config": {
    "label": "Participants",
    "slug": "participants",
    "external_id": "participants",
    "description": "The participants of the meeting.",
    "show_description": true,
    "required": false,
    "always_hidden": false,
    "hidden_if_empty": false,
    "primary": false,
    "settings": {
      "multiple": true,
      "only_allow_single_entry": false,
      "default_value": [
        { "type": "created_by" }
      ],
      "notify_assignees": true,
      "assignees_auto_follow": true,
      "show_all_organization_users": false,
      "show_in_focus": true
    }
  }
}
```

| Property | Type | Description | Example value |
| :-- | :-- | :-- | :-- |
| `type` | `string` | `"contact"` for both user field types. | `"contact"` |
| `field_type` | `string` | `"single_user"` or `"multi_user"`. | `"multi_user"` |
| `config.settings.multiple` (read-only) | `boolean` | Whether the field holds several users. `false` for `single_user`, and for a `multi_user` field with `"only_allow_single_entry": true`. | `true` |
| `config.settings.only_allow_single_entry` | `boolean` | `multi_user` only, Tape ignores it on `single_user`. Whether the Tape app lets the field hold only one user. Record requests through the API aren't checked, see [Rules the Tape app enforces](/docs/api/resource/field/overview#rules-the-tape-app-enforces). Default: `false`. | `false` |
| `config.settings.default_value` | `array` | The users a record created in the Tape app starts with, `[]` for none. See [User default value](/docs/api/resource/field/overview#user-default-value). A `single_user` field takes at most one entry. For an entry that stands for several users, it gets the first of them. | `[{ "type": "created_by" }]` |
| `config.settings.notify_assignees` | `boolean` | Whether Tape notifies users when they're added to the field. Default: `true`. | `true` |
| `config.settings.assignees_auto_follow` | `boolean` | Whether users follow the record when they're added to the field. Default: `true`. | `true` |
| `config.settings.show_all_organization_users` | `boolean` | Whether every member and guest of the organization can be selected, even without access to the record. With `false`, only users with access to the record can be selected. Default: `false`. | `false` |
| `config.settings.show_in_focus` | `boolean` | Whether the records assigned to a user through this field show in that user's **Focus**. This works only in an app with a [status field](/docs/api/resource/field/status). Default: `false`. | `true` |

## App creation

Use the [create app endpoint](/docs/api/resource/app#create-an-app) to create user fields together with a new app.

<EndpointBadge method="POST" url="https://api.tapeapp.com/v1/app" />

The example creates a meetings app in the workspace with ID `1`. The app gets a `single_user` field "Responsible for Note taking" and a `multi_user` field "Participants". A meeting created in Tape starts with its creator as a participant. With `show_in_focus`, meetings show in the **Focus** of their participants when the app also has a [status field](/docs/api/resource/field/status). The example leaves out other fields of a meetings app, like "Status", "Date" or "Notes".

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
    "name": "Meetings",
    "item_name": "Meeting",
    "fields": [
      {
        "field_type": "single_user",
        "config": {
          "label": "Responsible for Note taking",
          "description": "The person who takes notes during the meeting.",
          "required": false
        }
      },
      {
        "field_type": "multi_user",
        "config": {
          "label": "Participants",
          "description": "The participants of the meeting.",
          "required": false,
          "settings": {
            "default_value": [{ "type": "created_by" }],
            "show_in_focus": true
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
  "name": "Meetings",
  "item_name": "Meeting",
  "fields": [
    {
      "field_type": "single_user",
      "config": {
        "label": "Responsible for Note taking",
        "description": "The person who takes notes during the meeting.",
        "required": false
      }
    },
    {
      "field_type": "multi_user",
      "config": {
        "label": "Participants",
        "description": "The participants of the meeting.",
        "required": false,
        "settings": {
          "default_value": [{ "type": "created_by" }],
          "show_in_focus": true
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
  "workspace_name": "Team",
  "slug": "meetings",
  "external_id": "meetings",
  "name": "Meetings",
  "record_name": "Meeting",
  "item_name": "Meeting",
  "type": "database",
  "position": 0,
  "config": {
    "item_name": "Meeting",
    "name": "Meetings"
  },
  "fields": [
    {
      "field_id": 1,
      "external_id": "responsible_for_note_taking",
      "slug": "responsible_for_note_taking",
      "label": "Responsible for Note taking",
      "type": "contact",
      "field_type": "single_user",
      "config": {
        "label": "Responsible for Note taking",
        "slug": "responsible_for_note_taking",
        "external_id": "responsible_for_note_taking",
        "description": "The person who takes notes during the meeting.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": true,
        "settings": {
          "multiple": false,
          "default_value": [],
          "notify_assignees": true,
          "assignees_auto_follow": true,
          "show_all_organization_users": false,
          "show_in_focus": false
        }
      }
    },
    {
      "field_id": 2,
      "external_id": "participants",
      "slug": "participants",
      "label": "Participants",
      "type": "contact",
      "field_type": "multi_user",
      "config": {
        "label": "Participants",
        "slug": "participants",
        "external_id": "participants",
        "description": "The participants of the meeting.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": false,
        "settings": {
          "multiple": true,
          "only_allow_single_entry": false,
          "default_value": [
            { "type": "created_by" }
          ],
          "notify_assignees": true,
          "assignees_auto_follow": true,
          "show_all_organization_users": false,
          "show_in_focus": true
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

- Settings you leave out take their defaults. Users are notified and follow the record. Only users with access to the record can be selected. Records don't show in **Focus**.
- `default_value` applies to records created in the Tape app. Records you create through the API don't get it.
- Without `primary`, Tape makes the first field of the request the primary field. Here, that's "Responsible for Note taking".
- A new field with a `description` shows it as help text (`show_description` is `true`). Send `"show_description": false` to hide it.

**Requirements:** `apps:edit`, and a workspace role that may edit apps in the workspace. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

- A `default_value` entry with an unknown `type`, or the same entry twice, returns `400`. More than one entry on a `single_user` field returns `400`.
- A `user_id` or `user_group_id` that doesn't belong to your organization returns `400`.

## App update

Use the [update app endpoint](/docs/api/resource/app#update-an-app) to create new user fields in an app or to change existing ones.

<EndpointBadge method="PUT" url="https://api.tapeapp.com/v1/app/{appId}" />

The example splits the "Participants" field of the meetings app into internal and external participants. It renames the field with ID `2` to "Internal Participants" and creates a new `multi_user` field "External Participants". That field lets you select every member and guest of the organization, and its users aren't notified. The "Responsible for Note taking" field isn't in the request, so it stays unchanged.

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
          "label": "Internal Participants",
          "description": "The participants from your company.",
          "required": false
        }
      },
      {
        "field_type": "multi_user",
        "config": {
          "label": "External Participants",
          "description": "The participants from outside your company.",
          "required": false,
          "settings": {
            "show_all_organization_users": true,
            "notify_assignees": false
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
        "label": "Internal Participants",
        "description": "The participants from your company.",
        "required": false
      }
    },
    {
      "field_type": "multi_user",
      "config": {
        "label": "External Participants",
        "description": "The participants from outside your company.",
        "required": false,
        "settings": {
          "show_all_organization_users": true,
          "notify_assignees": false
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
  "workspace_name": "Team",
  "slug": "meetings",
  "external_id": "meetings",
  "name": "Meetings",
  "record_name": "Meeting",
  "item_name": "Meeting",
  "type": "database",
  "position": 0,
  "config": {
    "item_name": "Meeting",
    "name": "Meetings"
  },
  "fields": [
    {
      "field_id": 1,
      "external_id": "responsible_for_note_taking",
      "slug": "responsible_for_note_taking",
      "label": "Responsible for Note taking",
      "type": "contact",
      "field_type": "single_user",
      "config": {
        "label": "Responsible for Note taking",
        "slug": "responsible_for_note_taking",
        "external_id": "responsible_for_note_taking",
        "description": "The person who takes notes during the meeting.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": true,
        "settings": {
          "multiple": false,
          "default_value": [],
          "notify_assignees": true,
          "assignees_auto_follow": true,
          "show_all_organization_users": false,
          "show_in_focus": false
        }
      }
    },
    {
      "field_id": 2,
      "external_id": "participants",
      "slug": "participants",
      "label": "Internal Participants",
      "type": "contact",
      "field_type": "multi_user",
      "config": {
        "label": "Internal Participants",
        "slug": "participants",
        "external_id": "participants",
        "description": "The participants from your company.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": false,
        "settings": {
          "multiple": true,
          "only_allow_single_entry": false,
          "default_value": [
            { "type": "created_by" }
          ],
          "notify_assignees": true,
          "assignees_auto_follow": true,
          "show_all_organization_users": false,
          "show_in_focus": true
        }
      }
    },
    {
      "field_id": 3,
      "external_id": "external_participants",
      "slug": "external_participants",
      "label": "External Participants",
      "type": "contact",
      "field_type": "multi_user",
      "config": {
        "label": "External Participants",
        "slug": "external_participants",
        "external_id": "external_participants",
        "description": "The participants from outside your company.",
        "show_description": true,
        "required": false,
        "always_hidden": false,
        "hidden_if_empty": false,
        "primary": false,
        "settings": {
          "multiple": true,
          "only_allow_single_entry": false,
          "default_value": [],
          "notify_assignees": false,
          "assignees_auto_follow": true,
          "show_all_organization_users": true,
          "show_in_focus": false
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
- Renaming a field keeps its `slug`. The renamed field "Internal Participants" still has the slug `participants`.
- Settings you leave out stay as they are. Here, "Internal Participants" keeps its default value and its **Focus** setting.
- Sending `default_value` replaces the whole list. Send `null` or `[]` to remove it.
- `only_allow_single_entry` changes only what users can do in Tape. Users that a record already holds stay.
- Send `required`, `always_hidden` and `hidden_if_empty` with every field you update. Tape sets left-out switches to `false`. Without `description` and `show_description`, the help text stays as it is. See [Create and update fields](/docs/api/resource/field/overview#create-and-update-fields).
- Fields that aren't in the request stay unchanged.

**Requirements:** `apps:edit`, and **Full access** to the app. Works with a personal access token, an OAuth access token or a user API key.

**Errors**

- Every field you update needs `config.label`, even if the label stays the same. Without it, Tape rejects the request with `400` and `input_validation`. The message reads, for example, `Invalid input: data/fields/0/config must have required property 'label'`.
- A `user_id` or `user_group_id` that a request adds to `default_value` and that doesn't belong to your organization returns `400`.

## Next steps

- [User field value](/docs/api/resource/field-value/user): read and write the users of a record.
- [User](/docs/api/resource/user): find the users of your organization and their IDs.
- [Field](/docs/api/resource/field/overview): the properties all field types share.
- [App](/docs/api/resource/app): create, update and delete apps with their fields.
- [Capabilities](/docs/api/capabilities): what `apps:edit` allows.
