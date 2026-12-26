# Errors

> Use the HTTP status and the error_code of a response to find out why a request failed.

Use the HTTP status and the `error_code` of a response to find out why a request failed.

This is the response for a record that doesn't exist:

```json
{
  "status_code": 404,
  "endpoint": "/v1/record/123",
  "error_code": "record_not_exists",
  "error_message": "Record does not exist(123)!"
}
```

The HTTP status gives the class of the error. The response body adds detail in `error_code` and `error_message`.

## Error codes

| Status | error\_code | Description |
| --- | --- | --- |
| 400 | `validation` | The request is not valid: the body is not valid JSON, doesn't match the expected parameters, or the credential is invalid, malformed or can't be used for this endpoint. Check the `error_message` property for details. |
| 400 | `input_validation` | The body doesn't match the endpoint's schema. `error_message` starts with `Invalid input:` and names each property that fails, for example `data/name must NOT have fewer than 1 characters`. |
| 400 | `bad_request` | The request is malformed, for example an empty `inputs` array in a batch request. |
| 400 | `record_no_permission` / `app_no_permission` | The user has no permission for this record or app. |
| 400 | `record_deleted` | The record is in the trash. |
| 400 | `workspace_invalid_permission` | The user has no permission for this workspace, for example no **Admin** role in it. |
| 400 | `deletions_rejected` | The request was sent with `reject_deletions=true` and would delete a field, an option or a custom label, or change the format of a `multi_text` field. Tape applies nothing from the request. See [Update an app](https://developers.tapeapp.com/docs/api/resource/app#reject-deletions). |
| 400 | `dev_api_validation` | *Beta.* A block, record layout or user group request isn't valid, or Tape refuses the `children` or `form` you send when you create or update an app. The response adds an `errors` list that names each problem. See [Errors with an errors list](#errors-with-an-errors-list). |
| 400 | `dev_api_access_widening_rejected` | The request was sent with `reject_access_widening=true` and would let more people see or add data, or delete a block that the API can't restore. Tape applies nothing from the request and adds an `errors` list. A person makes such a change in Tape. See [Batch update blocks](https://developers.tapeapp.com/docs/api/resource/block/batch-update-blocks#reject-access-widening). |
| 401 | `dev_api_authentication` | The request carries no personal access token, OAuth access token or user API key. |
| 401 | `unauthorized` | The credential type isn't accepted for this endpoint (for example an automation API key on an endpoint that needs a credential acting for a user), or the user may not perform this operation. `error_message` says why. |
| 401 | `dev_api_invalid_access_token` | The OAuth access token is expired, revoked or otherwise no longer valid. Refresh it, or connect again. See [OAuth errors](https://developers.tapeapp.com/docs/api/oauth/authorization-flow#at-the-developer-api). |
| 403 | `forbidden` | The request is not allowed. If the response carries `WWW-Authenticate: Bearer error="insufficient_scope"`, the personal access token or OAuth access token lacks a [capability](https://developers.tapeapp.com/docs/api/capabilities) this endpoint requires. See [Insufficient capabilities](https://developers.tapeapp.com/docs/api/capabilities#insufficient-capabilities). Otherwise the operation was refused for another reason, such as the user's permissions; `error_message` says why. |
| 404 | `not_found` | The resource doesn't exist, isn't shared with the owner of the credential, or lies outside a personal access token's [content access](https://developers.tapeapp.com/docs/api/personal-access-tokens#content-selection). An unknown path, or a method a path doesn't support, also returns `not_found` (for example `Cannot GET /v1/recrods`). |
| 404 | `record_not_exists` | The requested record doesn't exist. |
| 404 | `app_not_exists` | The requested app doesn't exist. |
| 409 | `dev_api_conflict` | *Beta.* A block changed since you read it, so the `if_version` you sent is no longer its `version`. Tape saves nothing. Read the block again and decide whether to retry. See [Errors with an errors list](#errors-with-an-errors-list). |
| 409 | `conflict` | The resource is in a state that doesn't allow this operation, for example activating or running a broken automation. |
| 413 | `payload_too_large` | An uploaded file is too large. `error_message` names the limit. See [File](https://developers.tapeapp.com/docs/api/resource/file). |
| 429 | `user_too_many_requests` | This request exceeds the number of requests allowed. Wait the seconds in the `Retry-After` header, then retry. See [rate limits](https://developers.tapeapp.com/docs/api/request-limits#rate-limits). |
| 500 | `unknown` | An unexpected error occurred. Reach out to [Tape support](mailto:team@tapeapp.com). |

## Errors with an errors list

The [block](https://developers.tapeapp.com/docs/api/resource/block), [record layout](https://developers.tapeapp.com/docs/api/resource/record-layout) and [user group](https://developers.tapeapp.com/docs/api/resource/user-group) endpoints are in beta. When they refuse a request, the response has the usual keys plus an `errors` list. This is the response to an update of a block that changed since it was read:

*Response*

```json
{
  "status_code": 409,
  "endpoint": "/v1/block/e8e9a57a-766a-414b-ac46-501f8d200a34",
  "error_code": "dev_api_conflict",
  "error_message": "The request conflicts with the current state (1 error): /if_version: Block 'e8e9a57a-766a-414b-ac46-501f8d200a34' is at version 3, not 2: it changed since you read it. Read it again and retry.",
  "errors": [
    {
      "pointer": "/if_version",
      "code": "version_conflict",
      "message": "Block 'e8e9a57a-766a-414b-ac46-501f8d200a34' is at version 3, not 2: it changed since you read it. Read it again and retry."
    }
  ]
}
```

Each item of `errors` has three properties:

| Property | Description |
| --- | --- |
| `pointer` | Where the problem is, as a JSON Pointer into the request body. `""` is the whole body. A query parameter is named like a key at the top of the body, for example `/limit`. |
| `code` | What is wrong, for example `invalid_enum_value`, `read_only_key`, `duplicate_value`, `limit_exceeded` or `version_conflict`. The codes are stable. New codes may be added, so handle a code you don't know like `invalid_value`. See [Block errors](https://developers.tapeapp.com/docs/api/resource/block#errors). |
| `message` | What is wrong, in words. |

These endpoints answer like this:

| Case | Status | `error_code` | Item `code` |
| --- | --- | --- | --- |
| The body doesn't fit the endpoint, for example an unknown block type. | `400` | `dev_api_validation` | for example `invalid_enum_value` |
| The body sets a key that reads return but writes can't change, such as `version`. | `400` | `dev_api_validation` | `read_only_key` |
| The request exceeds a limit, for example a body that is too large, new blocks nested too deep, or a `limit` that is too high. The `message` names the limit. | `400` | `dev_api_validation` | `limit_exceeded` or `too_large` |
| Another record layout of the app has the `position` you sent. | `400` | `dev_api_validation` | `duplicate_value` |
| A block changed since you read it, and you sent its old `version` as `if_version`. | `409` | `dev_api_conflict` | `version_conflict` |
| A request sent with `reject_access_widening=true` would let more people see or add data, or delete a block that the API can't restore. | `400` | `dev_api_access_widening_rejected` | `operation_not_allowed` |
| You can see the app but don't have **Full access** to it, and the request changes its blocks or record layouts. | `403` | `forbidden` | none |
| The block or record layout in the path doesn't exist, or you can't see it. | `404` | `not_found` | none |
| The request uses an automation API key. These endpoints need a credential that acts for a user, so a personal access token, an OAuth access token or an existing user API key. This also applies to reads. | `400` | `validation` | none |

-   A long list is cut. `error_message` says when there are more problems than items.
-   Tape checks a request in stages and lists the problems of the first stage that fails. A request you fix after one `400` can return another `400` with new items.
-   A reference in the body that you can't see is refused like one that doesn't exist, with the item code `not_found`.

## General behavior

-   Endpoints can return other, more specific `error_code` values. Handle an unknown `error_code` by its HTTP status.
-   On most endpoints, a missing permission on a record or app returns `400`, not `403`. Check `error_code` to tell it apart from other `400` errors. The block and record layout endpoints refuse a write with `403` if you can see the app but don't have **Full access** to it.
-   A request body that isn't valid JSON returns `400` with `validation`. The message starts with "A valid JSON body is required for operation".

**Getting an error?**

**403 error**

Check the `WWW-Authenticate` header. With `insufficient_scope`, [fix the missing capability](https://developers.tapeapp.com/docs/api/capabilities#fix-a-missing-capability): create a new token, or ask the user of an OAuth app to approve it. If the message says that a [developer connection](https://developers.tapeapp.com/docs/api/oauth/clients#developer-connection) doesn't have the capability, add it to the connection in Tape first. Without that header, the user's own permissions in Tape refuse the request.

## Next steps

[

Capabilities

what each capability allows.

](https://developers.tapeapp.com/docs/api/capabilities)[

Authentication

send a valid credential.

](https://developers.tapeapp.com/docs/api/authentication)[

Request limits

avoid `429` responses.

](https://developers.tapeapp.com/docs/api/request-limits)[

Authorization flow

refresh an expired access token.

](https://developers.tapeapp.com/docs/api/oauth/authorization-flow)[

Block

every item code of the block endpoints.

](https://developers.tapeapp.com/docs/api/resource/block#errors)
