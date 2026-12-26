# current_record_restore

> Config reference for the Tape automation current_record_restore action, with its config keys, defaults and an example.

Use this action to restore the deleted record that an automation runs on.

> Tip
> 
> Read the live `config` shape of each action type from [`GET /v1/automation/meta/action`](https://developers.tapeapp.com/docs/api/resource/automation/discovery) before you build on it.

In the automation editor, this action is **Restore the current record** in the [Current record](https://developers.tapeapp.com/docs/api/resource/automation/reference/actions#current-record) family. Its `group` is `action`, and it needs a trigger with a record: `record_created`, `record_updated`, `record_deleted`, `record_comment_or_reply_created`, `date_field_arrived`, `automation_called` or `weblink_clicked`.

Send it in the `actions` array of [Create an automation](https://developers.tapeapp.com/docs/api/resource/automation/manage#create-an-automation) or [Update an automation](https://developers.tapeapp.com/docs/api/resource/automation/manage#update-an-automation). An update replaces the whole array, so include the other actions.

## Example

Under the `record_deleted` trigger, this action restores an employee record in an HR database app and attributes the restore to the user who last changed it:

```json
{
  "type": "current_record_restore",
  "config": {
    "author_id": { "kind": "variable", "source": "meta", "meta_type": "last_modified_by", "app_id": 87 }
  }
}
```

## Config

The action has no keys of its own. It takes only the keys that every record-changing action shares.

| Property | Type | Description | Example value |
| --- | --- | --- | --- |
| `author_id` | integer | [reference](https://developers.tapeapp.com/docs/api/resource/automation/dynamic-values) | User Tape attributes the restore to: a user ID, or a reference to the creator, the last modifier or a user field. Left out, the automation itself is the author. | `{ "kind": "variable", "source": "meta", "meta_type": "created_by", "app_id": 87 }` |
| `trigger_webhooks` | boolean | Whether the restore fires outbound webhooks. Default `false`. | `false` |
| `trigger_other_flows` | boolean | Whether the restore starts other automations. Currently without effect, because no trigger reacts to a restored record. Default `false`. | `false` |
| `silent` | boolean | Whether Tape sends no notifications for the restore. Currently without effect, because the restore never sends notifications. Default `false`. | `true` |

In the action menu of the automation editor, these keys are **Author**, **Trigger webhooks**, **Trigger automations** and **Silent**. To find a user ID for `author_id`, see [Retrieve organization users](https://developers.tapeapp.com/docs/api/resource/user#retrieve-organization-users).

## General behavior

-   No key is required. `"config": {}` restores the current record with the defaults.
-   The action restores the record the run works on. That record must be deleted, for example because the `record_deleted` trigger started the run, or because [`current_record_delete`](https://developers.tapeapp.com/docs/api/resource/automation/reference/actions/current-record-delete) ran earlier in the same run. Otherwise, the action fails when the automation runs. A [manual run](https://developers.tapeapp.com/docs/api/resource/automation/execution) starts with a live record, so put `current_record_delete` before this action to test it.
-   Without a trigger that has a record, validation reports the [broken reason](https://developers.tapeapp.com/docs/api/resource/automation/reference/errors#broken-reason-codes) `action_invalid`. `periodic` and `webhook_received` have no record.
-   Without `author_id`, the automation itself is the author. A user ID that Tape can't find gives the broken reason `action_user_missing`.
-   Tape returns `silent` on every read. It's `false` when you left it out.

## Requirements

-   To add or change this action through the API, your token needs the `automations:edit` capability. See [Capabilities](https://developers.tapeapp.com/docs/api/capabilities).
-   You must administer the workspace that the automation's database app belongs to.
-   The automation needs a trigger with a record.

## Next steps

[

current\_record\_delete

delete the current record.

](https://developers.tapeapp.com/docs/api/resource/automation/reference/actions/current-record-delete)[

Triggers

the `record_deleted` trigger and the others.

](https://developers.tapeapp.com/docs/api/resource/automation/reference/triggers)[

Dynamic values

build the reference for `author_id`.

](https://developers.tapeapp.com/docs/api/resource/automation/dynamic-values)[

Action examples

configs to copy for the common actions.

](https://developers.tapeapp.com/docs/api/resource/automation/action-examples)[

Actions

all 35 action types.

](https://developers.tapeapp.com/docs/api/resource/automation/reference/actions)
