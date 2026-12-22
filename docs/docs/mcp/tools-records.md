# Create and update records

> Add records to your databases and keep their field values up to date.

Add records to your databases and keep their field values up to date.

## Try a prompt

> Add three tasks to the Projects database, Website, CRM and Audit, all with status Open.

## Available tools

| Action | What it does | Tool name |
| --- | --- | --- |
| Add records | Create one or more records in a database. | `tape-create-records` |
| Change a record | Change field values on one record. | `tape-update-record` |

## Things to know

A write to a list-valued field, such as assignees or categories, replaces the whole list. The assistant reads the record first and sends back the values you want to keep.

New records are published right away. A write notifies people, fires webhooks and triggers automations, as a change by hand does. Ask your AI assistant to turn any of these off for a write.

The Tape MCP Server checks every field before it writes. A wrong field name, a name in the wrong case, an unknown option or a read-only field is refused, and nothing is written. No tool deletes a record.

## Technical reference

See the [technical reference](https://developers.tapeapp.com/docs/mcp/tools-records-reference) for each tool's details, capabilities, example prompts and limits.

## Next steps

[

Create and update records: technical reference

details, capabilities and limits of each tool.

](https://developers.tapeapp.com/docs/mcp/tools-records-reference)[

Work with files

attach files to a record.

](https://developers.tapeapp.com/docs/mcp/tools-files)[

Supported tools

every tool at a glance.

](https://developers.tapeapp.com/docs/mcp/supported-tools)
