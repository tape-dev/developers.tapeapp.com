# Work with files

> Attach files to records and put pictures on dashboards, forms and record layouts from your AI assistant.

Attach files to records and put pictures on dashboards, forms and record layouts from your AI assistant.

## Try a prompt

> Attach the signed contract PDF from my Documents folder to the Office move project.

This needs a client that can read files on your computer and send an HTTP request, such as Claude Code. In a chat-only client, add the file in Tape yourself.

## Available tools

| Action | What it does | Tool name |
| --- | --- | --- |
| Upload a file | Get a one-time upload URL for a file. | `tape-create-file-upload` |

## Things to know

-   **An upload takes three steps.** The assistant gets a one-time upload URL, sends the file to it, and writes the handle it gets back into a record or an image block.
-   **A file goes into an attachment or image field** of a record with `tape-create-records` or `tape-update-record`. On an update the assistant sends the files the field already holds too, because a write replaces the whole list.
-   **An uploaded picture can go into an image block** of a dashboard, a form or a record layout with `tape-update-blocks`.
-   **A file that is already attached to a record can be reused** without a new upload.
-   **There is no tool to download files.** A record or a comment that the assistant reads has a link to each of its files, and the link expires.

## Technical reference

See the [technical reference](https://developers.tapeapp.com/docs/mcp/tools-files-reference) for the tool's result, example prompts and limits.

## Next steps

[

Work with files: technical reference

the upload steps, the result and the limits.

](https://developers.tapeapp.com/docs/mcp/tools-files-reference)[

Create and update records

put an uploaded file into a record.

](https://developers.tapeapp.com/docs/mcp/tools-records)[

Build dashboards, forms and record layouts

put an uploaded picture on a dashboard, a form or a record layout.

](https://developers.tapeapp.com/docs/mcp/tools-blocks)[

Supported tools

every tool at a glance.

](https://developers.tapeapp.com/docs/mcp/supported-tools)
