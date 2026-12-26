# Rate limits

> How many Tape MCP tool calls you can make, and what to do when you are rate limited.

Use this page to plan how many Tape MCP tool calls an assistant can make, and to handle a rate-limited call.

MCP tool calls draw on the same per-user budget as the rest of the Tape API, 2,000 credits per minute. See [Request limits](https://developers.tapeapp.com/docs/api/request-limits). Everything that acts as you shares the budget:

-   signed-in MCP clients and other connected apps
-   your personal access tokens
-   a legacy user API key, if you still have one

So connecting another client doesn't buy extra throughput. The MCP server adds no limit of its own on top.

The *base* request cost is 10 credits, which would be 200 calls per minute. Several routes charge a multiple of it, so treat 200 as a ceiling, not an expectation:

-   A search costs 50 credits (5× base), and so does each further page of results. That works out to roughly 40 searches per minute.
-   Reading one view with `tape-fetch` costs 20.
-   A call that writes an app, its blocks or its record layouts costs more than base. That holds for `tape-create-app`, `tape-update-app`, `tape-update-blocks` and `tape-update-record-layout`. Reading an app, or all blocks of a dashboard, form or record layout, costs more than base too. The cost is flat per call, however many blocks it holds.
-   Listing records, comments, automations or runs costs more than base, and so do creating and updating a record, creating and updating a view, and `tape-get-apps`. `tape-create-records` charges for each record in the call.
-   A single tool call can bill more than one route. `tape-fetch` with `type: "app"`, `"workspace"`, `"app_blocks"` or `"record_layout"` makes two, and so does `tape-get-comments` without a cursor. `tape-create-records`, `tape-update-record` and `tape-update-app` read before they write, so they bill more than one route too.

Some [API resource](https://developers.tapeapp.com/docs/api/introduction) pages list the cost of their endpoints. In the REST API, the `X-Retry-Cost` header shows the cost of every request.

## When you hit the limit

Through MCP, a limited call returns a tool error, not an HTTP `429`. When Tape reports how long to wait, the error says so:

```text
Error: Tape API rate limit exceeded. Wait 28 seconds before retrying.
```

Wait that long, then retry. Without a reported wait, the error reads `Error: Tape API rate limit exceeded. Wait before retrying.` The budget refills within about a minute. MCP responses don't carry the REST headers `Retry-After`, `X-Retry-Remaining` and `X-Retry-Reset`.

A refused call still costs credits, because capability checks run after rate limiting. It costs what the routes it reached cost. Retrying a call your token can't make uses up the budget without ever succeeding.

> Rate limited?
> 
> Ask the assistant to work in smaller batches and to stop searching in parallel. Prefer one `tape-query-records` call with a filter over many `tape-fetch` calls in a loop. Send related block changes as one `tape-update-blocks` call. When you need the complete picture, prefer `tape-get-apps` (with `tape-list-shared-records`) over repeated searches.

## Next steps

[

Request limits

the budget the Tape API and MCP share.

](https://developers.tapeapp.com/docs/api/request-limits)[

Supported tools

choose the tool that needs the fewest calls.

](https://developers.tapeapp.com/docs/mcp/supported-tools)[

Security best practices

what a connected client can reach.

](https://developers.tapeapp.com/docs/mcp/security)
