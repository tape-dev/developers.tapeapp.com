---
id: personal-access-tokens
title: Personal access tokens
sidebar_label: Personal access tokens
description: Named API credentials that you limit to specific capabilities, workspaces, and apps, and revoke one by one.
---

import MediaFrame from '@site/src/components/media-frame/media-frame.component';
import DeveloperNewTokenPng from '@site/static/docs/api/personal-access-tokens/developer-new-token.png';
import NewTokenDialogPng from '@site/static/docs/api/personal-access-tokens/new-token-dialog.png';
import CreateTokenMp4 from '@site/static/docs/api/personal-access-tokens/create-token.mp4';

A personal access token (PAT) is a named credential for one integration that can only do what you allow it to.

Unlike the [user API key](/docs/api/authentication#user-api-key), which can do everything your account can do, a token carries two grants:

- **Capabilities:** what the token may do, for example read records. See [Capabilities](/docs/api/capabilities).
- **Content access:** which workspaces and apps the token may reach.

Tokens start with the prefix `tape_pat_`.

Guests of an organization can't create personal access tokens. If a member becomes a guest, their tokens stop working until they're a member again.

Use a personal access token when you call the API directly, for yourself or to act in Tape on a user's behalf. [OAuth](/docs/api/oauth/overview) is mainly for MCP clients, for apps that members of your organization connect through a [developer connection](/docs/api/oauth/clients#developer-connection), and for integrations registered by Tape. See [Which credential to use](/docs/api/authentication#which-credential-to-use).

:::info Can a token reach more than you can?
A token's access is your own permissions, narrowed by its capabilities and again by its content access. Granting a capability never reaches beyond what you can reach yourself. When you lose access to a workspace, every token you own loses it too.
:::

<a id="creating-a-token"></a>

## Create a token

<MediaFrame caption="Create a personal access token on the Developer page.">
<video width="100%" controls muted preload="metadata" src={CreateTokenMp4}></video>
</MediaFrame>

1. Select your profile picture, then select **Preferences**.
2. In the settings window, select **Developer** (under **Features**). The **Personal access tokens** tab opens.
3. Under **Personal access tokens (PATs)**, select **New token**.

<MediaFrame caption="Select New token to create a token."><img src={DeveloperNewTokenPng} alt="Developer page in the settings window with the New token button" /></MediaFrame>

4. Enter a **Token name**, for example "Monthly sales report".
5. Under **Content access**, keep **All** or select only the workspaces and apps the integration needs.
6. Under **Capabilities**, keep **All** or select only what the integration needs, for example **Read records**.
7. Select **Create token** and copy the token.

<MediaFrame caption="Choose the content access and capabilities, then create the token."><img src={NewTokenDialogPng} alt="New personal access token dialog with one workspace and the capability Read records" /></MediaFrame>

:::caution Tape shows the token only once
Copy the token right away and store it in a safe place, such as your integration's secret store. Tape keeps only a hash, so it can't show the value again. If you lose it, revoke the token and create a new one.
:::

The token list then shows each token's name, content access, capabilities, status, creation date and last use, but no part of the token itself.

:::note Need different capabilities or content access?
You can rename a token later. To change its capabilities or content access, create a new token and revoke the old one.
:::

<a id="using-a-token"></a>

## Use a token

Send the token as a bearer token, the same way as a user API key:

```shell
curl https://api.tapeapp.com/v1/record/1 \
  -H "Authorization: Bearer tape_pat_0a1b2c3d..."
```

A personal access token works for the Developer API (`/v1/*`) and for the [Tape MCP Server](/docs/mcp/connect-with-token). It can't create or manage personal access tokens; you do that in Tape while signed in.

## Content access {#content-selection}

When you create a token, you choose its reach:

| Content access | What the token can reach |
| --- | --- |
| **All** | Every workspace and app you can reach, including ones created later. |
| **Only some** | Clear **All** and select the workspaces and apps the token may reach. |

A selected *workspace* includes every app in it, also apps added later. A selected app does *not* include its workspace. See [Limits](#limits) for how many you can select.

### General behavior

- A request for a resource outside the token's content access returns `404`, as if the resource didn't exist.
- List endpoints return `200` with fewer results. This applies to [`GET /v1/app`](/docs/api/resource/app), [`GET /v1/workspace/org`](/docs/api/resource/workspace), `GET /v1/automation/org`, [shared records](/docs/api/resource/record#retrieve-shared-records), the automation run history, and [search](/docs/api/resource/search).
- Some endpoints name the resource in the request body: `workspace_id` when you create an app, `record_id`s when you batch-update record permissions, and `trigger_workflow_def_id` when you generate an automation weblink. Tape checks these against the token's content access too.
- Creating a workspace requires a token with **All**. A new top-level workspace has no parent that content access could name.

:::caution Content access limits a credential, not your data
Content access doesn't isolate data, hide data from you, or change anyone's permissions.

Related records of a record in a selected app come back as read-only previews (ID, title, creation date, app, and workspace), even from apps the token didn't select. The previews stay within your own permissions.
:::

<a id="revoking-a-token"></a>

## Revoke a token

Revoke a token in the same **Developer** section. Revocation applies from the next request on.

Revoking one token doesn't affect your other tokens, your user API key, or your account. Revoked tokens stay in the list until you delete them, so you keep a record of what existed.

:::caution Webhooks outlive the token that created them
A webhook created through the API keeps delivering after you revoke the token that created it. Delete those webhooks separately.
:::

## Limits

| Limit | Value |
| --- | --- |
| Active tokens per user | 20 |
| Selected workspaces per token | 50 |
| Selected apps per token | 50 |
| Token name length | 500 characters |

## Rate limits

A personal access token has no rate limit budget of its own. Your user API key, all your tokens and your [OAuth](/docs/api/oauth/overview) connections share one per-user budget, so more tokens don't mean more throughput. See [Request limits](/docs/api/request-limits).

## Attribution

A token acts as you. Records it creates or changes show you as the author, and it sends emails on your behalf. To show an integration under its own name, create a dedicated user for it and create the token from that account.

<a id="keeping-tokens-safe"></a>

## Keep tokens safe

- **Never commit a token** to source control or put it in a client-side app. A token in a browser bundle is public.
- **Use one token per integration**, so you can revoke one without breaking another.
- **Grant the fewest capabilities that work.** A reporting integration needs only read capabilities.
- **Select only the workspaces and apps the integration needs.**
- Secret-scanning tools recognize the `tape_pat_` prefix, so they can spot a leaked token.
- If a token may have leaked, revoke it first and investigate afterwards.

## Next steps

- [Quickstart](/docs/guide/api/getting-started): retrieve your first record with a token.
- [Capabilities](/docs/api/capabilities): what each capability allows.
- [Request limits](/docs/api/request-limits): the per-user budget all your tokens share.
- [Authentication](/docs/api/authentication): compare tokens with OAuth and the user API key.
- In the Help Center: [Personal access tokens](https://help.tapeapp.com/en/articles/18449281-personal-access-tokens)
