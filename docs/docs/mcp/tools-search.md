# Search and read information

> Find databases, records and people, and read what you need before you change anything.

Find databases, records and people, and read what you need before you change anything.

## Try a prompt

> Find the app where we track customer onboarding, then show me the records that are still open and who owns them.

## Available tools

| Action | What it does | Tool name |
| --- | --- | --- |
| Find apps | List the apps you can see, a page at a time, with the workspace of each one. | `tape-get-apps` |
| Find what is shared with you | List records you reach individually, in apps you can't open. | `tape-list-shared-records` |
| Search by words | Search app names and record titles and content. | `tape-search` |
| Read one thing | Read one app, record, view, workspace, automation or run by its ID, the connected account, or a specification. | `tape-fetch` |
| Find workspaces | List the workspaces you're a member of. | `tape-get-workspaces` |
| Find people | Find people in your organization by name. | `tape-get-users` |
| Find records | List a database's records with filters, or run a saved view. | `tape-query-records` |

## Things to know

Search finds things by words. To list the records that match a condition, such as every open task, the assistant queries the database with filters. Every filter must match, and no tool sorts records or sums their values. A saved view keeps its own sort.

The Tape MCP Server reaches only what you can reach. A token limited to selected workspaces and apps narrows that further. Records shared with you in apps you can't open are listed only by `tape-list-shared-records`. Search finds them when your words match.

Reading an ID with the wrong type can return a different, unrelated item, so the assistant takes the type from wherever it got the ID. Each timestamp comes with a UTC twin, which the assistant uses to sort and compare.

`tape-fetch` also reads the blocks of dashboards, forms and record layouts (beta). See [Build dashboards, forms and record layouts](https://developers.tapeapp.com/docs/mcp/tools-blocks).

## Technical reference

See the [technical reference](https://developers.tapeapp.com/docs/mcp/tools-search-reference) for each tool's details, capabilities, example prompts and limits.

## Next steps

[

Search and read information: technical reference

details, capabilities and limits of each tool.

](https://developers.tapeapp.com/docs/mcp/tools-search-reference)[

Create and update records

change what you found.

](https://developers.tapeapp.com/docs/mcp/tools-records)[

Supported tools

every tool at a glance.

](https://developers.tapeapp.com/docs/mcp/supported-tools)
