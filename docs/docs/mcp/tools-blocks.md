# Build dashboards, forms and record layouts

> Ask your AI assistant for a dashboard with reports, a form that creates records or a record layout, and the Tape MCP Server builds it. These tools are in beta.

Ask your AI assistant for a dashboard with reports, a form that creates records or a record layout that decides how a record looks, and the Tape MCP Server builds it in Tape.

> Beta
> 
> Building dashboards, forms and record layouts with the Tape MCP Server is in beta, so details can still change. Dashboards, forms and record layouts in the Tape app aren't in beta.

## Try a prompt

> Create a dashboard for the Projects database with the number of projects, the total budget and a bar chart by status. Add a form for new project requests and a compact record layout with name and status side by side.

## Available tools

| Action | What it does | Tool name |
| --- | --- | --- |
| Create a dashboard or form | Create a dashboard app or form app, optionally with its first blocks. | `tape-create-app` with `type` `dashboard` or `form` |
| Change a dashboard or form | Change an app's name, icon, description and title settings, and a form's display settings. | `tape-update-app` |
| Change blocks | Create, update, move, delete and restore the blocks of a dashboard, a form or a record layout, all in one change. | `tape-update-blocks` |
| Create or change a record layout | Create a record layout of a database app, change its name, icon, position and settings, or make it the default. | `tape-update-record-layout` |
| Read blocks | Read the blocks of a dashboard or form, the record layouts of a database app, one record layout, or the block grammar. | `tape-fetch` with `type` `app_blocks`, `record_layout` or `block_spec` |

The beta covers everything in this table. Creating and changing database apps with `tape-create-app` and `tape-update-app` isn't in beta.

## What you can build

-   **Dashboards** with text, headings, links, images, embeds and reports. A report is a number, a pie, doughnut, bar or line chart, or a list, computed over a database app.
-   **Forms** whose submissions create records in one database app. The form shows field blocks of that app, and Tape adds the submit button.
-   **Record layouts** of a database app, with field blocks, related records, a details panel beside the record, and a separate layout for phones.
-   **Structure in all three** with columns, tabs, boxes, groups, sections, toggles, bulleted and numbered lists, dividers and a table of contents.
-   **Rules** that show or hide a block, for example by field value, user or device. Rules change what people see, not what they can access.

## What stays in the Tape app

A person does these things in the Tape app. The API can do them too, unless the table says otherwise. See [What only the API offers](https://developers.tapeapp.com/docs/mcp/tools-blocks-reference#what-only-the-api-offers).

| Area | The Tape MCP Server | In the Tape app or with the API |
| --- | --- | --- |
| Deleting | Deletes blocks, and restores them with the result of the delete. Refuses to delete a block it couldn't restore. | Delete records, apps, fields, field options and record layouts. |
| Forms | Sets the database app a form creates records in, once, when it creates the form. | Change that app later. Decide what people may do with the record they submitted, for example view or edit it. |
| Reports | Adds reports that count only the records each viewer may see. | Set a report to ignore record permissions. |
| Record layouts | Creates layouts, changes them and sets the default. | Assign a layout to people, user groups, guests or visitors. Pin or delete a layout. |
| Publishing | Has no tool for it. | Publish a form or dashboard with a link, or embed a form in a website, in the Tape app only. |
| Field settings | Creates and changes fields with their settings. | Set field access, relation search filters and record templates for relation fields, in the Tape app only. |
| Callouts | Reads a callout, changes its style and rules, and changes the blocks inside it. For a highlighted note, it creates a box with a background color instead. | Create a callout, in the Tape app only. Delete one. |

## Things to know

-   **You need full access to the app** to change its blocks or record layouts. To create a form, you also need full access to the database app it creates records in. The connection needs the capability `apps:edit`, and `apps:read` to read them. See [Access](https://developers.tapeapp.com/docs/mcp/tools-blocks-reference#access).
-   **The Tape MCP Server is available on every plan.** In Tape, reports, record layouts and rules are part of the Premium and Enterprise plans. See [Pricing](https://get.tapeapp.com/pricing/).
-   **Every call is all or nothing.** If Tape refuses one part, it applies none of it.
-   **A dashboard or form is addressed by its app ID, a record layout by its own ID.** A database app holds no blocks itself. Its records open in record layouts, and each layout has a `desktop` and a `mobile` tree.
-   **Blocks carry a version.** The assistant reads the blocks first and can send their versions along. Then Tape refuses a change to a block that someone else edited in the meantime.
-   **A field block can create a field.** The Tape MCP Server can't delete that field, and a retried call creates a second one.
-   **A new record layout reaches no one at first.** People see it when you make it the default, or when a person assigns or pins it. The default applies to everyone without an assigned layout.
-   **Changes fire webhooks.** Changing an app or its blocks counts as a change of the app and fires its [`app.update` webhook](https://developers.tapeapp.com/docs/api/resource/webhook).

## Technical reference

See the [technical reference](https://developers.tapeapp.com/docs/mcp/tools-blocks-reference) for each tool's arguments, commands, results, errors and limits.

## Next steps

[

Build dashboards, forms and record layouts: technical reference

arguments, commands and results of each tool.

](https://developers.tapeapp.com/docs/mcp/tools-blocks-reference)[

Manage databases and views

create the database app a form or dashboard draws on.

](https://developers.tapeapp.com/docs/mcp/tools-databases)[

Security best practices

what the access guard refuses.

](https://developers.tapeapp.com/docs/mcp/security#the-access-guard)[

Block

build the same dashboards, forms and record layouts through the API.

](https://developers.tapeapp.com/docs/api/resource/block)[

Record layout

record layouts through the API, with assignments and pins.

](https://developers.tapeapp.com/docs/api/resource/record-layout)[

Supported tools

every tool at a glance.

](https://developers.tapeapp.com/docs/mcp/supported-tools)
