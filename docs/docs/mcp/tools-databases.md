# Manage databases and views

> Create databases and their fields, organize them in workspaces, and add views that show the right records.

Create databases and their fields, organize them in workspaces, and add views that show the right records.

## Try a prompt

> Create a Projects database in the Operations workspace with fields for name, budget and status (Open, Done), then add a board view grouped by status.

## Available tools

| Action | What it does | Tool name |
| --- | --- | --- |
| Create a database | Create a database app, optionally with its fields. | `tape-create-app` |
| Change a database | Change a database's name, record name, description and icons, and add or change fields. | `tape-update-app` |
| Add a view | Create a saved table, list or board view. | `tape-create-view` |
| Adjust a view | Change how an existing view shows records. | `tape-update-view` |
| Create a workspace | Create a workspace. | `tape-create-workspace` |
| Change a workspace | Change a workspace's name, description or icon. | `tape-update-workspace` |

## Things to know

`tape-create-app` creates a database unless you send another `type`. The same tool creates dashboards and forms (beta), and `tape-update-app` changes them. See [Build dashboards, forms and record layouts](https://developers.tapeapp.com/docs/mcp/tools-blocks).

A field change resets flags you leave out, such as required, so the assistant reads the app first. No tool deletes a field, an option, a view or a workspace.

Every tool refuses an argument it doesn't declare, and nothing is done. A Tape icon on an app, field or workspace reads back with one of ten colors when one is set.

## Technical reference

See the [technical reference](https://developers.tapeapp.com/docs/mcp/tools-databases-reference) for each tool's details, capabilities, example prompts and limits.

## Next steps

[

Manage databases and views: technical reference

details, capabilities and limits of each tool.

](https://developers.tapeapp.com/docs/mcp/tools-databases-reference)[

Build dashboards, forms and record layouts

show your data in dashboards, forms and record layouts.

](https://developers.tapeapp.com/docs/mcp/tools-blocks)[

Supported tools

every tool at a glance.

](https://developers.tapeapp.com/docs/mcp/supported-tools)
