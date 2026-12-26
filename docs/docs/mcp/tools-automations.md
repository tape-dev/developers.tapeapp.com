# Work with automations

> Read automations and their run history, create and change them, and run one from your AI assistant when you need it.

Read automations and their run history, create and change them, and run one from your AI assistant when you need it.

## Try a prompt

> Show me which automations failed this week, and pause the one that sends the reminder emails.

## Available tools

| Action | What it does | Tool name |
| --- | --- | --- |
| Find automations | List the automations in workspaces you administrate. | `tape-get-automations` |
| See what ran | List runs with what ran, when, and whether it worked. | `tape-get-runs` |
| Read one automation or run | Read an automation's definition, or one run with the log of every step. | `tape-fetch` |
| Create an automation | Create an automation in an app. It starts paused. | `tape-create-automation` |
| Change an automation | Change, activate or pause an automation. | `tape-update-automation` |
| Run an automation | Run one automation now, with real effects. | `tape-run-automation` |

## Things to know

-   Every automation tool needs the **Admin** role in the app's workspace, plus its own capability.
-   An automation belongs to one database app. Dashboards and forms hold no automations.
-   A new automation is paused. Its trigger starts no runs until someone activates it, but `tape-run-automation` can already run it with real effects.
-   No tool deletes an automation. Pausing is the way to stop one.
-   Running an automation starts a program somebody wrote. Its actions can send email, call other systems and change or delete records, with the automation's own access, not yours. The assistant reads the automation first and tells you what it does.

## Technical reference

See the [technical reference](https://developers.tapeapp.com/docs/mcp/tools-automations-reference) for each tool's details, the trigger and action catalog, example prompts and limits.

## Next steps

[

Work with automations: technical reference

arguments, results, catalog and limits of each tool.

](https://developers.tapeapp.com/docs/mcp/tools-automations-reference)[

Automations

how automations work in Tape.

](https://developers.tapeapp.com/docs/automations/introduction)[

Supported tools

every tool at a glance.

](https://developers.tapeapp.com/docs/mcp/supported-tools)
