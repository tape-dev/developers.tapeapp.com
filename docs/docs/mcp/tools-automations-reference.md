# Work with automations: technical reference

> Arguments, results, example prompts, the trigger and action catalog and limits of the automation tools of the Tape MCP Server.

Find details, example prompts and limits for the tools on [Work with automations](https://developers.tapeapp.com/docs/mcp/tools-automations).

An automation is a saved program that belongs to one app. It has a trigger, an optional filter, and an ordered list of actions. These tools need their own three capabilities, which a normal read-only token doesn't carry and which a token can hold independently of one another. See [the capability table](https://developers.tapeapp.com/docs/mcp/connect-with-token#choose-capabilities).

| Capability | Tools |
| --- | --- |
| `automations:read` | `tape-get-automations`, `tape-get-runs`, `tape-fetch` with `type: "automation"` or `type: "automation_run"` |
| `automations:edit` | `tape-create-automation`, `tape-update-automation` |
| `automations:run` | `tape-run-automation` |

Every automation route also requires the **Admin** role in the app's workspace. That's a role, not a capability, so no broader token fixes it, and no automation tool reports it as a capability problem:

-   `tape-get-automations` returns an empty page and no error. An account that administrates nothing sees exactly what an organization with no automations sees.
-   `tape-get-runs` lists only runs in workspaces you administrate, and returns an empty page and no error if you administrate none. When `app_ids`, `workspace_ids` or `automation_ids` names one you don't administrate, it answers "not found".
-   Everything else, including `tape-fetch` with `type: "automation"` or `type: "automation_run"`, answers "not found".

Every timestamp comes twice. The plain one is in your timezone without an offset, and its `_utc` twin is in UTC. Sort and compare on the `_utc` one.

## List automations

`tape-get-automations`

Lists the automations in workspaces the account administrates, one page at a time. It's the usual way to get an automation ID. `tape-get-runs` also carries `automation_id` on every row it returns.

**Example prompts:**

-   "What automations run on the deals app?"
-   "Is there an automation that sends the welcome email?"
-   "Which automations are paused?"

**Good to know:**

-   **An empty list doesn't prove the organization has no automations.** This tool shows only automations in workspaces where the account is an admin. A token limited to some content shows only those in the workspaces and apps it covers. Say "I can't see any", not "there are none".
-   **`query` matches the automation's name only.** It finds names that contain the text, ignoring case. An empty `query` is refused. Leave it out to list everything.
-   **There is no app filter.** Filter on `app_id` in the results yourself.
-   **Names are not unique.** When several automations match, show the matches with their app instead of picking one.
-   **Page with `limit` and `cursor`.** Pass `next_cursor` back as received and stop when `has_more` is `false`. `total` is counted on the first page and stays the same while you page.
-   **Each automation comes with its definition.** You get `automation_id`, `app_id`, `workspace_id`, `name`, `paused`, `broken`, `trigger`, `filter`, `actions` and the created and updated timestamps. `description` and `broken_reason` come only when they are set.
-   **Action settings come back in full, including credentials for connected systems.** Treat the results as sensitive.
-   **`trigger`, `filter` and `actions` use Tape's automation grammar.** See [The automation definition](#the-automation-definition). Send them back to `tape-update-automation` unchanged unless you mean to change them. One exception is the `webhook_url` of a `webhook_received` trigger. Remove it, because Tape refuses it on a write.

## List runs

`tape-get-runs`

Lists executions of automations, with what ran, when, and whether it worked. Every filter is optional.

**Example prompts:**

-   "Did the invoice automation run last night?"
-   "Show me everything that failed today"
-   "How often did this automation run this week?"

**Good to know:**

-   **Filter by `automation_ids`, `app_ids`, `workspace_ids` or `status`.** `status` takes `pending`, `running`, `completed`, `failed` and `cancelled`. An empty list is refused, so leave out a filter you don't need.
-   **Filter by time with `created_at_from_utc` and `created_at_to_utc`.** Both take `YYYY-MM-DD HH:mm:ss` in UTC, and the upper bound is inclusive to the second.
-   **Don't use this tool to check whether an automation exists.** Read it with `tape-fetch` and `type: "automation"` instead.
-   **Tape keeps only about 30 days of runs.** No runs is no evidence that an automation never runs or is broken. Read `paused` and `broken` on the automation for that.
-   **Simulation runs from the Tape interface never appear here.**
-   **`type` is `manual`** for a run somebody started by hand, including through `tape-run-automation`, and **`regular`** for one a trigger fired.
-   **Each row tells you what happened.** You get `run_id`, the automation, its app and workspace, `status`, `type`, `failure_reason` and `error_message`. You also get the record or automation that triggered the run, durations, the number of actions it used, and the created, started and completed timestamps.
-   **Page with `limit` and `cursor`.** On later pages send the cursor with the same arguments as before. `total` is counted on the first page.

## Read one automation

`tape-fetch` with `type: "automation"`

Reads one automation by its `id`, with the same fields as a row of `tape-get-automations`. Read it before you change it, and before you run it.

**Example prompts:**

-   "What does the welcome email automation do?"
-   "Show me the trigger and filter of this automation"

**Good to know:**

-   **IDs are unique per kind only.** An app or record ID sent as `id` names an unrelated automation or none.

## Read one run

`tape-fetch` with `type: "automation_run"`

Reads one execution, including the log of every step in `logs`. The log has an entry for the trigger, the filter, and each action that ran, with one entry per iteration for actions inside a loop. An action has no entry when it's deactivated, when the run didn't reach it, or when Tape skipped it because a needed setting is empty. Use this type for "why did that fail".

**Example prompts:**

-   "Why did this automation run fail?"
-   "What exactly did the automation do on this record?"

**Good to know:**

-   **It's addressed by `run_id`, never by `id`.** A `run_id` is a *string* and comes only from a `tape-get-runs` row. Pass it back exactly as you received it. It holds only letters, digits, `-` and `_`. Sending an `automation_id` instead doesn't reliably fail. Runs and automations use separate sequences, so the same number is often valid for both, and an unrelated run's log can come back with no error at all.
-   **Each log entry has a `type` and a `status`.** `type` is `trigger`, `filter`, `action` or `exception`. `status` is `in_progress`, `success`, `failure`, `skipped` or `cancelled`. An entry also carries a `label`, its `messages` with a `level` each, the `action_id`, the `record_id` and when it was logged.
-   **To diagnose a failure, find the log entry whose `status` is `failure` and read its `messages`.** That names the step that broke, which the run's own `error_message` usually doesn't.
-   **The `action_id` on a log entry points at an action in the automation's stored `actions` list.** Action IDs stay stable while you send each action back with its `id`. Tape gives a new ID to an action sent without one. So an `action_id` from an older run may no longer match once an action was dropped or sent back without `id`. Check the entry's `label` as well before you tell somebody which action failed.
-   **A refusal tells you nothing about the run.** Tape gives the same answer for a run that never existed, is past the retention window or was deleted. It answers the same for a run in another organization, or in a workspace you don't administrate. That way nobody can probe run IDs.

## Create an automation

`tape-create-automation`

Creates an automation in an app, with a `name` and, optionally, a `description`, `trigger`, `filter` and `actions`. Tape creates it *paused*, and its trigger starts no runs until somebody activates it with `tape-update-automation`. The response is the automation as stored, with its `automation_id`.

**Example prompts:**

-   "Create an automation that sets the status to Overdue when the due date passes"
-   "Draft an automation that posts a comment whenever a deal is won"

**Good to know:**

-   **Read the automation schema before you compose `trigger`, `filter` or `actions`.** See [The automation definition](#the-automation-definition).
-   **`app_id` is permanent.** An automation can't move to another app later. Dashboards and forms hold no automations.
-   **Without a `trigger` the automation never runs on its own.** Without a `filter` every trigger event runs it. Leave out `actions` to add them later with `tape-update-automation`.
-   **Names are not unique, and Tape accepts a duplicate.** Check `tape-get-automations` first, above all before you retry after a timeout.
-   **A definition Tape refuses is not saved.** Tape checks the shape of `trigger`, `filter` and `actions`, and the error names the property it refused. Nothing is created until the whole call is accepted.
-   **`broken` is `false` after every create and is no verdict on what you wrote.** Tape checks the whole definition when you activate, and refuses activation if it's invalid. That refusal is the real check.
-   **No tool deletes an automation.** A wrong create leaves a paused automation that a person has to remove in Tape. Prefer correcting one over creating a second.

This call creates a paused automation that comments on every new project:

```json
{
  "app_id": 90231,
  "name": "Welcome comment on new projects",
  "trigger": { "type": "record_created", "config": {} },
  "actions": [
    {
      "type": "current_record_comment_create",
      "group": "action",
      "config": { "comment_content": ["Thanks, we will review this project this week."] }
    }
  ]
}
```

```json
{
  "automation": {
    "automation_id": 514347,
    "app_id": 90231,
    "workspace_id": 22693,
    "name": "Welcome comment on new projects",
    "paused": true,
    "broken": false,
    "trigger": { "type": "record_created", "config": {} },
    "filter": null,
    "actions": [
      {
        "id": "8dc2f4f8-73b2-4261-a023-2749fd88f925",
        "group": "action",
        "type": "current_record_comment_create",
        "config": { "silent": false, "comment_content": ["Thanks, we will review this project this week."] }
      }
    ],
    "created_at": "2026-12-19 17:11:30",
    "created_at_utc": "2026-12-19 16:11:30",
    "updated_at": "2026-12-19 17:11:30",
    "updated_at_utc": "2026-12-19 16:11:30"
  }
}
```

## Change, activate or pause an automation

`tape-update-automation`

Changes an automation's `name`, `description`, `trigger`, `filter` or `actions`, and activates or pauses it with `is_paused`. Send only what you mean to change. The response is the automation as stored. Check `paused` after a change. `broken` and `broken_reason` keep the last verdict Tape stored, and a change made with this tool doesn't update them.

**Example prompts:**

-   "Pause the invoice reminder automation"
-   "Activate the automation I created earlier"
-   "Change this automation to fire on Won instead of Qualified"

**Good to know:**

-   **Activating is a real-world event.** `is_paused: false` makes the automation run against live data from that moment. It sends email, calls external systems, and changes or deletes records according to its actions. Show a person what it does before you activate it.
-   **Tape refuses to activate an automation with an invalid definition.** Activation checks the whole definition, not the `broken` flag, so it can refuse one that reads `broken: false`.
-   **An automation that reads `broken: true` stays blocked, even after you correct and activate it here.** Its trigger starts no runs, and `tape-run-automation` refuses it. A person has to change and save it in the Tape app to clear the flag.
-   **`is_paused: true` is the only way to stop an automation.** No tool deletes one.
-   **A change and an activation in one call are two steps.** Tape saves the change first. If the activation is refused, the automation stays changed and paused.
-   **An omitted argument stays as it is.** A call with nothing to change is refused.
-   **`null` clears `description`, `trigger` and `filter`, but not `name`, which refuses it.** Without a trigger the automation never runs on its own. `null` on a filter is the dangerous one. An automation with no filter acts on every trigger event, which is *wider* than before, not narrower.
-   **`actions` replaces the whole list and doesn't merge.** An action you leave out is deleted. To change one action, read the automation with `tape-fetch` and `type: "automation"`, edit that action and send the whole list back. Sending `[]` is accepted and leaves an automation that does nothing, which can still be activated.
-   **Send each action back with its `id` to keep it.** An action without `id`, or with an `id` already used in the list, gets a new one. Run logs then no longer match it.
-   **There is no version check.** A change someone makes in Tape between your read and your write is overwritten.

## Run an automation once

`tape-run-automation`

Runs one automation now, with real effects. It's the only tool that runs an automation on request. Changes made with other tools can still trigger automations.

**Example prompts:**

-   "Run the monthly report automation now"
-   "Trigger the welcome sequence for this new contact"

**Good to know:**

-   **This runs a program somebody else wrote.** Its effects aren't limited to Tape. Its actions can email people, call external URLs, run custom code, and create, change or delete records. None of that is visible from this tool's arguments. Read the automation first with `tape-fetch` and `type: "automation"`, and say what it does. There is no dry run and no undo.
-   **The automation runs with its own access, not yours.** It can reach apps outside your token's content access. See [Automations run with their own access](https://developers.tapeapp.com/docs/mcp/connect-with-token#automations-run-as-their-owner).
-   **Names are not unique.** Ask when you're not sure which automation is meant.
-   **Send the one argument the trigger needs.** Send `record_id` for a trigger about a record (created, updated, deleted, a date arriving, a comment, a call from another automation, a clicked weblink). The record must be in the automation's app. For `webhook_received`, send either `webhook_payload` or `use_last_received_webhook_payload: true`, never both. For a periodic trigger or an automation without a trigger, send none of them.
-   **`webhook_payload` is the body to run with.** Send it as the JSON object the real sender posts, or the raw body as one string. A property the actions reference but the payload lacks runs as empty, not as an error.
-   **`use_last_received_webhook_payload` replays the last body Tape received, attachments included.** That can also be a body you sent with `webhook_payload`. If the automation never received one, it still runs, with an empty body.
-   **You can still run a paused automation this way.** Pausing stops its trigger. It doesn't disable manual runs. Tape refuses to run an automation that reads `broken: true`.
-   **Success means "queued", never "it ran" or "it worked".** The response is a message without a run ID. The automation's own filter still applies, so a record that doesn't match produces no run, and this call still succeeds.
-   **Find the result in `tape-get-runs`.** Look for a `manual` run of this automation created after your call. It can take a moment, so don't run it again because it hasn't appeared yet. A failed or timed-out call doesn't prove nothing ran either, so check `tape-get-runs` before you retry.
-   **`automations:run` works without the other automation capabilities.** Finding and reading the automation still needs `automations:read`.

This call runs the automation once on one record:

```json
{
  "automation_id": 514347,
  "record_id": 180528199
}
```

```json
{
  "message": "Queued: automation 514347 will run once, possibly after a delay. Find the run with tape-get-runs (automation_ids [514347]) as a \"manual\" run; none appears if the Record does not match the automation's filter."
}
```

`tape-get-runs` with `{"automation_ids": [514347]}` then lists the run:

```json
{
  "total": 1,
  "automation_runs": [
    {
      "run_id": "84020547",
      "automation_id": 514347,
      "automation_name": "Welcome comment on new projects",
      "app_id": 90231,
      "app_name": "Projects",
      "workspace_id": 22693,
      "status": "completed",
      "type": "manual",
      "created_at": "2026-12-19 17:11:35",
      "created_at_utc": "2026-12-19 16:11:35",
      "started_at": "2026-12-19 17:11:35",
      "started_at_utc": "2026-12-19 16:11:35",
      "completed_at": "2026-12-19 17:11:35",
      "completed_at_utc": "2026-12-19 16:11:35",
      "execution_duration_ms": 234,
      "waiting_duration_ms": 39,
      "num_consumed_actions": 1,
      "failure_reason": null,
      "error_message": null,
      "triggered_on_record_id": 180528199,
      "triggered_by_automation_id": null
    }
  ],
  "has_more": false,
  "next_cursor": null
}
```

## The automation definition

The automation schema describes every trigger type, action type and condition operator Tape has, each with the settings it accepts. Read it as the resource `tape://docs/automation-schema`, which needs no credential. For one type, use `tape://docs/automation-schema/{block_type}` with a trigger type, an action type or a field type. If your client can't read resources, use `tape-fetch` with `type: "automation_schema"`, which needs a credential but no capability.

The schema returns `triggers`, `actions` and `filter_operators_by_field_type`. Each trigger and action has a `type`, a `label`, a `description` and a `config_schema`. Each action also has its `group`. Each operator has its `operator`, a `label`, a `description` and its `value_arity`.

The three parts of a definition have these shapes.

```json
{
  "trigger": { "type": "<trigger type>", "config": {} },
  "filter": { "operator": "and", "rows": [] },
  "actions": [{ "type": "<action type>", "group": "action", "config": {} }]
}
```

-   **`config` is `{}` for a trigger without settings.**
-   **Every action needs its `type` and its `config`.** Send `config` as `{}` when the action has no settings. You can leave out `group`, because it follows from the `type`.
-   **Actions run in list order.**
-   **A text setting is a list.** It mixes literal strings and variable references.
-   **Send actions you read back unchanged,** with their `id` and, where they come back, `custom_name`, `deactivate`, `continue_on_error` and `code`. An action sent without its `deactivate: true` is active again.
-   **A property the schema marks `readOnly` is refused on write.** Tape sets it itself, for example the `webhook_url` of a `webhook_received` trigger. Remove it before you send a trigger back.
-   **A condition that reads back with a `subject` but no `operator` can't be sent back.** These are **Has been added** and **Has been deleted** on an attachment or image field, and **Item has been added**, **Item has been deleted** and **Changed item contains** on a checklist. Only the Tape app can set them. Leave out `filter` or `actions` to keep them, or change that part in the Tape app.

### Triggers

| Trigger | What starts the automation |
| --- | --- |
| `record_created` | A record is created in the database. |
| `record_updated` | A record in the database changes. `trigger_on_changes_field_ids` limits it to changes of these fields. Leave it out for any field. An empty list selects no field, so the automation never fires and activation refuses it. |
| `record_deleted` | A record in the database is deleted. |
| `record_comment_or_reply_created` | Someone adds a comment or reply to a record. |
| `date_field_arrived` | A date is reached, from a field, the creation date or the last change date. An offset before or after it and a time of day are optional settings. |
| `automation_called` | Another automation calls this one. It can limit which apps may call it and define input variables. |
| `periodic` | A recurring schedule, by minutes, hours, days, weeks or months, or once. |
| `webhook_received` | An inbound webhook arrives at the automation's own URL, which Tape assigns. |
| `weblink_clicked` | Someone clicks a weblink that a `current_record_generate_automation_weblink` action created. |

### Actions

**Records**

| Action | What it does |
| --- | --- |
| `record_create` | Creates a record in a database. |
| `current_record_update` | Updates the current record. |
| `current_record_delete` | Deletes the current record. |
| `current_record_restore` | Restores the current record after it was deleted. |
| `current_record_get_previous_revision` | Loads the previous revision of the current record. |
| `referenced_records_update` | Updates records the current record references. |

**Comments**

| Action | What it does |
| --- | --- |
| `current_record_comment_create` | Adds a comment to the current record. |
| `current_record_comment_or_reply_reply_create` | Adds a reply to the current comment or reply. |
| `current_record_comment_or_reply_delete` | Deletes the current comment or reply. |

**Collections of records**

| Action | What it does |
| --- | --- |
| `collect_app_records` | Collects records from a database, optionally filtered and limited. |
| `collect_app_view_records` | Collects the records of a view, optionally limited. |
| `collect_referenced_records` | Collects records the current record references. |
| `collected_records_collect_referenced_records` | Collects records that the records of a collection reference. |
| `filter_record_collection` | Filters a collection. |
| `sort_record_collection` | Sorts a collection. |
| `clear_record_collection` | Empties a collection. |
| `collected_records_update` | Updates every record in a collection. |
| `collected_records_comment_create` | Adds a comment to every record in a collection. |
| `collected_records_call_automation` | Calls another automation for every record in a collection. |
| `collected_records_send_email` | Sends an email for every record in a collection. |
| `rollup_iterable_values` | Aggregates values, for example count, sum, average, median, minimum or maximum, into a variable. |

**Other automations and weblinks**

| Action | What it does |
| --- | --- |
| `current_record_call_automation` | Calls another automation with the current record. |
| `current_record_generate_automation_weblink` | Creates a weblink that calls an automation with the current record. It can expire after a click or a set time, or never. |
| `display_webpage` | Shows a webpage in a weblink flow. |
| `redirect_user` | Sends the person in a weblink flow to a URL. |

**Email, files and other systems**

| Action | What it does |
| --- | --- |
| `send_email` | Sends an email, optionally from your own email account and with files attached. |
| `create_pdf` | Renders an HTML template to a PDF file. |
| `http_call` | Sends an HTTP request to an outside URL. |
| `authenticated_http_call` | Sends an HTTP request signed by an authentication provider. Providers are set up in Tape, not here. Without a provider the action is skipped when the automation runs. |

**Code, variables and flow**

| Action | What it does |
| --- | --- |
| `custom_code` | Runs JavaScript code in the automation sandbox. |
| `custom_variable` | Computes a variable for later actions. |
| `delay` | Pauses the run for a short, fixed time. |
| `exit` | Ends the run with success or failure. |
| `for_loop` | Runs nested actions for each item of a list. |
| `conditional` | Runs nested actions only when a condition holds, and other actions when it doesn't. |

Actions that create, change, delete or comment on records also take `author_id`, `trigger_webhooks`, `trigger_other_flows` and `silent`. They set who the change is attributed to, whether webhooks and other automations see it, and whether it sends notifications.

### Control flow

`for_loop` and `conditional` have the group `control_flow`. Every other action has the group `action`.

-   **`for_loop`** takes an `iterable` and runs its `action_rows` once per item. `break_condition` ends the loop early, and `continue_condition` skips to the next item. A run log has one entry per iteration for each nested action.
-   **`conditional`** runs its `action_rows` when `condition` holds, and its `else_action_rows` when it doesn't.

`condition`, `break_condition` and `continue_condition` use the same grammar as the automation's filter, except that they can be an empty group. An empty `condition` always holds. An empty `break_condition` or `continue_condition` is ignored.

### Conditions

A filter is a group with an `operator` of `and` or `or` and a list of `rows`. Each row is another group or a condition, shaped like this.

```json
{
  "subject": { "kind": "variable", "source": "field", "field_id": "<field id>", "field_type": "<field type>" },
  "operator": "<operator>",
  "value": { "type": "text", "text": ["Urgent"] }
}
```

-   **Take field IDs and field types from `tape-fetch` with `type: "app"`.**
-   **A condition can also test something other than a field.** Its `subject` then has the `source` `meta` (for example when the record was created), `trigger` (for example a webhook property) or `action` (for example the files an email action is about to attach). A condition written as code has `code` instead of `subject`, `operator` and `value`.
-   **A `value` is tagged by its type.** The tags are `text`, `number`, `ids`, `date`, `boolean` and `entity_type`. A `date` value can be relative, with an `operator`, a `unit` and an `amount`.
-   **Some operators take no `value`.** These are `is_empty`, `is_not_empty`, `has_changed`, `is_completed` and `is_incomplete`. Operators that compare against several values take a list.
-   **`has_changed`, `has_changed_to` and `has_changed_to_any_of` need a previous revision.** The automation must have the `record_updated` trigger. In the condition of an action, a `current_record_get_previous_revision` action must also come before it, and the field must belong to the automation's app.
-   **To run without a filter, leave `filter` out when you create the automation.** On `tape-update-automation`, send `filter: null` to remove it. An empty top-level group is refused. So is an empty group inside another group, in a filter and in the conditions of an action.

This table lists the operators per field type. `glob_pattern`, `has_changed`, `has_changed_to` and `has_changed_to_any_of` are refused in the conditions of `collect_app_records`, `collect_referenced_records` and `collected_records_collect_referenced_records`, and in the `search_condition` that sets a relation field.

| Field type | Operators |
| --- | --- |
| `single_text`, `multi_text` | `is`, `is_not`, `contains`, `does_not_contain`, `is_empty`, `is_not_empty`, `has_changed` |
| `single_category`, `single_relation`, `single_user` | `is`, `is_not`, `is_any_of`, `is_none_of`, `is_empty`, `is_not_empty`, `has_changed`, `has_changed_to` |
| `multi_category`, `multi_relation`, `multi_user` | `has_any_of`, `has_all_of`, `is_exactly`, `has_none_of`, `is_empty`, `is_not_empty`, `has_changed`, `has_changed_to_any_of` |
| `status` | `is`, `is_not`, `is_any_of`, `is_none_of`, `is_completed`, `is_incomplete`, `is_empty`, `is_not_empty`, `has_changed`, `has_changed_to` |
| `single_date`, `range_date`, `last_modified_on` | `is`, `is_not`, `is_before`, `is_after`, `is_empty`, `is_not_empty`, `has_changed` |
| `created_on` | `is`, `is_not`, `is_before`, `is_after`, `is_empty`, `is_not_empty` |
| `number` | `is`, `is_not`, `greater_than`, `greater_or_equal_than`, `less_than`, `less_or_equal_than`, `is_empty`, `is_not_empty`, `has_changed` |
| `unique_id` | `is`, `is_not`, `less_than`, `greater_than`, `less_or_equal_than`, `greater_or_equal_than`, `is_empty`, `is_not_empty` |
| `calculation` | `is`, `is_not`, `contains`, `does_not_contain`, `starts_with`, `ends_with`, `greater_than`, `greater_or_equal_than`, `less_than`, `less_or_equal_than`, `is_before`, `is_after`, `is_empty`, `is_not_empty`, `has_changed` |
| `single_attachment`, `multi_attachment`, `multi_image` | `contains`, `does_not_contain`, `starts_with`, `ends_with`, `glob_pattern`, `is_empty`, `is_not_empty`, `has_changed` |
| `multi_email`, `multi_phone`, `multi_link` | `contains`, `does_not_contain`, `starts_with`, `ends_with`, `is_empty`, `is_not_empty`, `has_changed` |
| `single_location` | `contains`, `does_not_contain`, `is_empty`, `is_not_empty`, `has_changed` |
| `checklist` | `is`, `is_not`, `is_any_of`, `is_none_of`, `contains`, `does_not_contain`, `is_completed`, `is_incomplete`, `is_before`, `is_after`, `is_empty`, `is_not_empty`, `has_changed`, `has_changed_to` |
| `created_by` | `is`, `is_not`, `is_any_of`, `is_none_of`, `is_empty`, `is_not_empty` |
| `last_modified_by` | `is`, `is_not`, `is_any_of`, `is_none_of`, `is_empty`, `is_not_empty`, `has_changed`, `has_changed_to` |

## Next steps

[

Work with automations

what the assistant can do with automations.

](https://developers.tapeapp.com/docs/mcp/tools-automations)[

Connect with a token

why automations run with their own access.

](https://developers.tapeapp.com/docs/mcp/connect-with-token#automations-run-as-their-owner)[

Security best practices

treat automation capabilities as heavier write capabilities.

](https://developers.tapeapp.com/docs/mcp/security)
