# Work with files: technical reference

> The upload steps, result, example prompts and limits of the file tool of the Tape MCP Server.

Find the upload steps, the result and the limits of the tool on [Work with files](https://developers.tapeapp.com/docs/mcp/tools-files).

## Upload a file

`tape-create-file-upload`

Gets a short-lived URL that accepts a file upload without authentication, so you can attach the file to a record or show it in an image block. The tool takes no arguments and needs `records:edit`.

Attaching takes three steps:

1.  Call this tool.
2.  POST the file to `upload_url` as `multipart/form-data`, under the form field named in `form_field_name`. Send no `Authorization` header.
3.  Write the handle from the upload response, such as `temporary-file-2041674`, into an attachment or image field with `tape-create-records` or `tape-update-record`. For a picture on a dashboard, a form or a record layout, write it into an image block with `tape-update-blocks`.

**Returns** the upload URL, its expiry, the upload limits and the next step:

```json
{
  "upload_url": "https://api.tapeapp.com/v1/file/upload/signed?token=3f9a1c7e...",
  "expires_at": "2026-12-19T16:16:08.149Z",
  "method": "POST",
  "content_type": "multipart/form-data",
  "form_field_name": "file",
  "next_step": "POST the file to \"upload_url\" ONCE, as multipart/form-data under the field name \"file\", with NO Authorization header. …"
}
```

The example leaves out `max_file_size_bytes` and `max_files_per_request`. Read the limits from the result instead of hard-coding them.

| Key | Description |
| --- | --- |
| `upload_url` | The URL to send the file to. It holds a token and works for one request. |
| `expires_at` | When the URL expires, in UTC. |
| `method` | `POST`. |
| `content_type` | `multipart/form-data`. |
| `form_field_name` | The form field the file goes under. Any other name is refused. |
| `max_file_size_bytes` | The largest file the URL accepts. |
| `max_files_per_request` | How many files one request can carry. |
| `next_step` | What to do with the upload response. |

The upload answers `201` with the file and its handle in `file_id`. Several files in one request answer a list:

```json
{
  "file_id": "temporary-file-2041674",
  "name": "contract.txt",
  "size": 28,
  "mimetype": "text/plain",
  "created_on": "2026-12-19 17:11:20",
  "created_on_utc": "2026-12-19 16:11:20",
  "link": "https://s3.eu-central-1.amazonaws.com/tape-attachments/..."
}
```

Write the handle into an attachment field in your next call. A new record takes it as the field's value:

```json
{
  "app_id": 90231,
  "records": [
    {
      "name": "Office move",
      "status": "Planned",
      "budget": 12000,
      "files": ["temporary-file-2041674"]
    }
  ]
}
```

Once attached, the field reports a permanent numeric `file_id`. On an update, send the files the field already holds together with the new handle, because a write replaces the whole list:

```json
{
  "record_id": 180528199,
  "fields": {
    "files": [20652155, "temporary-file-2041683"]
  }
}
```

**Example prompts:**

-   "Attach this PDF to the Office move project"
-   "Upload the floor plan and put it on the property record"
-   "Put our logo at the top of the dashboard"

**Good to know:**

-   **The URL works for exactly one request and needs no authentication of its own.** Treat it as a secret until it expires. Several files can go in that one request, under the same form field name and up to `max_files_per_request`. For a second request, call the tool again.
-   **A refused upload usually spends the URL.** A refusal for file size or file count spends it, and so does any refusal after Tape stored a file. Only a request with no file, or whose first file is under the wrong field name, keeps it. A spent or expired URL needs a new call.
-   **Write the handle in your next call.** It has no published lifetime, and nothing renews it. If the write is refused, upload again.
-   **An image field takes only images.** Tape refuses an uploaded file that isn't an image there. If you reuse the numeric `file_id` of such a file, Tape leaves it out without an error. Put it into an attachment field.
-   **A write replaces the whole list of files.** Read the record first and send its current `file_id` values with the new handle. The handle alone removes every other file of that field.
-   **A file already attached to a record needs no upload.** Reuse its numeric `file_id`, also on other records. A file of a comment or reply works the same way in an attachment field, with the `file_id` from `tape-get-comments`, such as `comment-file-5001`.
-   **An image block takes the handle too.** Send `{"type": "image", "image": {"image": {"type": "file_upload", "file_upload": {"id": "temporary-file-…"}}}}`, see [Block types](https://developers.tapeapp.com/docs/mcp/tools-blocks-reference#block-types). Tape copies the picture into its own storage.
-   **The file never passes through the MCP server.**
-   **Tape checks `records:edit` when it creates the URL, not when you upload.** So a read-only token is refused at the first step.
-   **A client that can't make HTTP requests of its own can't do step 2.** The assistant asks you to attach the file in the Tape web app instead. For a file it doesn't have, it asks you for it.

## Next steps

[

Work with files

what the assistant can do with files.

](https://developers.tapeapp.com/docs/mcp/tools-files)[

Update a record

attach the uploaded file.

](https://developers.tapeapp.com/docs/mcp/tools-records-reference#update-a-record)[

File

the same upload through the REST API, with the file size limit.

](https://developers.tapeapp.com/docs/api/resource/file)[

Security best practices

keep upload URLs secret.

](https://developers.tapeapp.com/docs/mcp/security)
