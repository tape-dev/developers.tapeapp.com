---
id: clients
title: Register an OAuth client
sidebar_label: Register a client
description: Get an OAuth client ID for Tape. Create a developer connection for an app your organization uses, let an MCP client register itself, or have Tape register an integration for several organizations.
---

import ConsentTapeMcpPng from '@site/static/docs/api/oauth/clients/consent-tape-mcp.png';
import MediaFrame from '@site/src/components/media-frame/media-frame.component';

Get the client ID that every [OAuth](/docs/api/oauth/overview) app needs.

There are four ways to get a client ID:

| How                                                                        | Best for                                                            | Client secret            | On the consent screen                  |
| -------------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------ | -------------------------------------- |
| [Developer connection](#developer-connection)                              | An app you build that members of your organization connect          | Yes, shown once          | The connection's name, with the badge **Unverified** |
| [Client ID metadata document](#client-id-metadata-document)                | MCP clients and AI platforms                                        | None, public client      | Its client ID URL, or its name if Tape recognizes it                   |
| [Dynamic client registration](#dynamic-client-registration)                | MCP clients that support it                                         | None, public client      | Its redirect host, its name if Tape recognizes it, or the badge **Unverified** |
| [Registered by Tape](#a-client-registered-by-tape)                         | Integrations and partner products that users of several organizations connect | Optional       | Your app's name                                                        |

Do you only call the API from your own code? You need no client at all. Use a [personal access token](/docs/api/personal-access-tokens).

## Create a developer connection {#developer-connection}

A developer connection is an OAuth client that you create yourself in Tape. Your app gets a client ID and a client secret, and every member of your organization can connect it with their own Tape account.

Organization owners, organization admins and members can create developer connections on every plan. Guests can't. Step by step with screenshots: [Developer connections](https://help.tapeapp.com/en/articles/19006129-developer-connections) in the Help Center.

1. Select your organization name at the top of the sidebar, then select **Settings**. You can also select your profile picture, then **Preferences**.
2. Under **Features**, select **Developer**, then select the **Developer connections** tab.
3. Select **New connection**.
4. Enter a **Connection name**. Members see it on the consent screen.
5. Under **Redirect URIs**, enter each URL that Tape may send members back to, and press Enter after each one. See [Where Tape may redirect](#redirect-uris).
6. Under **Capabilities**, clear what your app doesn't need. **All** is selected to start with.
7. Select **Create connection**.

The dialog closes and the connection's page opens. Under **OAuth connection**, it shows what your app needs:

| Field                 | Use it for                                                                                                     |
| --------------------- | -------------------------------------------------------------------------------------------------------------- |
| **Client ID**         | `client_id` in the [authorization request](/docs/api/oauth/authorization-flow#2-send-the-user-to-tape) and at the token endpoint. |
| **Client secret**     | [Client authentication](#client-authentication) at the token and revocation endpoints. Select the eye button (**Show client secret**), then **Copy and close**. |
| **Authorization URL** | `https://api.tapeapp.com/oauth/authorize`, where your app sends members to connect. Add the query parameters of the [authorization request](/docs/api/oauth/authorization-flow#2-send-the-user-to-tape). |

:::caution Tape shows the client secret only once
Copy it before you leave or reload the connection's page. Store it in your backend's secret store. Never ship it in a browser, mobile, or desktop app.
:::

### General behavior

- **Confidential, with PKCE.** Every developer connection has a client secret, and every authorization needs [PKCE](/docs/api/oauth/authorization-flow#1-create-a-pkce-verifier-and-challenge) with `S256`. Send the secret with `client_secret_basic` or `client_secret_post`.
- **Only your organization can connect it.** Members of the organization it was created in can connect it. A user of another organization sees a message on the consent screen asking them to switch to an account of that organization.
- **The capabilities are a ceiling.** Each member's own Tape permissions still apply on top. See [Capabilities of a developer connection](#capabilities-of-a-developer-connection).
- **On the consent screen,** Tape shows the connection's name with the badge **Unverified**. Every member approves it themselves.
- **Approved only.** With this policy, members can connect the developer connection after an organization owner or admin has connected it once. A developer connection that someone already uses when the policy is turned on is approved automatically. Owners and admins set this policy under **Connections** in the settings window. It requires the Premium or Enterprise plan.
- **Its connections expire** like those of every client except a confidential one that Tape registered. See [How it works](/docs/api/oauth/overview#how-it-works). As a confidential client, it keeps the refresh token from the code exchange for the whole connection.
- **It belongs to the organization.** Members see and manage the developer connections they created. Organization owners and admins see and manage every one. A developer connection keeps working when its creator leaves the organization.
- **Each person can have a limited number of active developer connections.** When you reach it, Tape shows `The connection couldn’t be created.` Delete a connection you no longer need.

### Capabilities of a developer connection

The capabilities on the connection's page are the most your app can ever get. They're the [capabilities](/docs/api/capabilities) of a personal access token, without a choice of workspaces and apps.

- **An authorization request that asks for more** gets only the scopes the connection allows. The consent screen and the token response's `scope` show what the member granted.
- **An authorization request without `scope`** gets every capability of the connection.
- **An authorization request with no scope in common** fails with `AUTHORIZE_SCOPE_OUTSIDE_CAPABILITIES`.
- **A removed capability** stops working at once for every member already connected.
- **An added capability** applies only to members who connect afterwards.
- **A call outside the capabilities** gets a `403` that names the missing capability. Authorizing again doesn't add it. See [Insufficient capabilities](/docs/api/capabilities#insufficient-capabilities).

### Refresh the client secret

1. On the connection's page, under **OAuth connection**, select the arrows button next to **Client secret** (**Refresh client secret**).
2. Select **Refresh**.
3. Select **Copy and close**, and deploy the new secret.

The old secret stops working at once, with no transition period. Until your app has the new secret, it can't connect members or refresh tokens. Members who already connected your app stay connected.

### Delete a developer connection

On the connection's page, under **Danger zone**, select **Delete**, then confirm with **Delete**. Everyone who connected your app is disconnected at once. You can't undo this.

## A client registered by Tape

A developer connection serves only the organization it was created in. Does your integration or partner product need users of *several* Tape organizations to connect it? Then Tape registers its client.

Email [team@tapeapp.com](mailto:team@tapeapp.com) with:

- your app's *name*, a short description, and its website,
- its *redirect URIs*: the exact URLs Tape may send the user back to (see [Redirect URIs](#redirect-uris)),
- whether it has a *backend* that can keep a secret (a _confidential_ client), or runs entirely on the user's device or in a browser (a _public_ client),
- for a confidential client, whether your app keeps *one* connection per Tape user. With that setting, a new sign-in replaces the user's previous connection. This is usual for a "Sign in with Tape" backend. See the [integration guide](/docs/api/oauth/sign-in-with-tape).

You receive a client ID that starts with `tape_oc_`. A confidential client also gets a client secret that starts with `tape_ocs_`.

:::caution Tape shares the secret only once
Store the client secret in your backend's secret store. Never ship it in a browser, mobile, or desktop app.
:::

### General behavior

- The consent screen shows a client registered by Tape under your app's name.
- A confidential client's connections never reach an absolute expiry. An unattended sync keeps running as long as it refreshes at least once every 90 days.

:::tip Rotating the client secret?
When Tape rotates your client secret, the previous secret keeps working for a transition period: seven days, unless agreed otherwise. Deploy the new secret before the old one stops.
:::

## Register a client yourself

An MCP client or AI platform can't be registered by hand for every server it talks to. Self-registration lets it connect to the [Tape MCP server](/docs/mcp/overview) without anyone setting it up first. Tape supports the two standard ways to do this.

Both create a *public* client. A public client has no secret and proves possession with [PKCE](/docs/api/oauth/authorization-flow#1-create-a-pkce-verifier-and-challenge) alone.

Tape treats a client that registers itself as an MCP client:

- Its consent screen reads **Connect with Tape MCP**.
- Organization owners and admins manage it under **Tape MCP** in their settings.

<MediaFrame caption="A self-registered client asks to connect with Tape MCP."><img src={ConsentTapeMcpPng} alt="Consent screen titled Connect with Tape MCP for a self-registered client, with Select organization, the scopes, Continue and Cancel" /></MediaFrame>

### Client ID metadata document {#client-id-metadata-document}

With a client ID metadata document, the client ID *is* an `https` URL. That URL serves a JSON document that describes the client. Tape fetches the document the first time a user starts a sign-in, so there is no registration request at all.

```json title="https://app.example.com/oauth/client-metadata.json"
{
  "client_id": "https://app.example.com/oauth/client-metadata.json",
  "client_name": "Example Assistant",
  "client_uri": "https://app.example.com",
  "redirect_uris": ["https://app.example.com/oauth/callback", "http://127.0.0.1/callback"],
  "grant_types": ["authorization_code", "refresh_token"],
  "response_types": ["code"],
  "token_endpoint_auth_method": "none"
}
```

#### Requirements

**The URL** must:

- use `https` and have a path,
- contain no credentials or fragment,
- be in canonical form and at most 2048 characters long,
- have a domain name as its host, not an IP address, and name no port.

**The document** must:

- name the URL itself as its `client_id`,
- list at least one `redirect_uris` entry, each one [admissible](#redirect-uris),
- be a public client: `token_endpoint_auth_method` is `none`, or `none` appears in `token_endpoint_auth_methods_supported`,
- include `authorization_code` in `grant_types`, if `grant_types` is present.

Tape ignores members it doesn't use.

#### How Tape fetches the document

- Tape requests the document on port 443, follows no redirects, and waits at most 5 seconds.
- The response must be `200 OK` with `Content-Type: application/json`, uncompressed, and at most 5 KB.
- Tape caches a document for up to an hour, so a change can take that long to apply.

Your host is unreachable, times out, answers `5xx`, `408` or `429`, or returns something that isn't a JSON document of at most 5 KB? Tape keeps using the last good copy for up to a day.

Your host answers any other `4xx`, a redirect, or a document that breaks the rules above? Tape discards its copy. Sign-ins stop until the host serves a valid document again.

#### On the consent screen

The consent screen shows the app by its client ID URL, or by its own name if Tape recognizes it. Tape doesn't mark it **Unverified**, because the document's address shows who published it. The document's `client_name` doesn't appear.

### Dynamic client registration

A client can also register by posting its metadata to the registration endpoint. No authentication is needed.

```shell
curl https://api.tapeapp.com/oauth/register \
  -H "Content-Type: application/json" \
  -d '{
    "client_name": "Example Assistant",
    "redirect_uris": ["http://127.0.0.1/callback"]
  }'
```

```json title="Response (201 Created)"
{
  "client_id": "tape_oc_8f14e45fceea167a5a36dedd4bea2543",
  "client_id_issued_at": 1791000000,
  "client_name": "Example Assistant",
  "redirect_uris": ["http://127.0.0.1/callback"],
  "grant_types": ["authorization_code", "refresh_token"],
  "response_types": ["code"],
  "token_endpoint_auth_method": "none"
}
```

The response echoes what Tape *accepted*. It can differ from what you sent:

- **Public clients only.** Tape issues no client secret and replaces any `token_endpoint_auth_method` with `none`.
- **Redirect URIs are filtered.** Tape drops inadmissible entries and echoes the rest. The request fails with `invalid_redirect_uri` only when none remain. Send at most 10 entries and 4096 characters in total.
- **`client_name`** is cut to 100 characters and defaults to the first redirect URI's host. Tape ignores `logo_uri`. It keeps `client_uri` only when it is an `https` URL, without credentials, on the host of one of your `https` redirect URIs.
- **`scope` and `grant_types` never limit the client.** You choose scopes per authorization request, and Tape issues a refresh token either way. Tape drops unsupported `grant_types` values.

The request fails with `invalid_client_metadata` when:

- `grant_types` is present without `authorization_code`,
- `response_types` is anything other than `["code"]`,
- the redirect URIs exceed the limits above,
- the body isn't a JSON object, or a member has the wrong type, such as `redirect_uris` as a string.

#### General behavior

- **Registration is idempotent for 24 hours.** Posting identical metadata again returns the same client ID. Every installation that registers with the same metadata shares one client ID, so treat it as public.
- **Unused registrations expire.** Tape deletes a client that no user connected within 25 hours of registering, and eventually one whose connections have all ended. When the authorization endpoint then refuses your client ID with `AUTHORIZE_CLIENT_INVALID`, register again. A browser sees an error page, and a request that sends `Accept: application/json` gets a `400` with an `invalid_client` body.
- **On the consent screen,** a client whose redirect URIs are all `https` on one host appears under that host, or under its own name if Tape recognizes it. Any other self-registered client, one that returns to a loopback address or a custom URL scheme, carries the badge **Unverified**.

## Where Tape may redirect {#redirect-uris}

The same rules apply to every kind of client. A redirect URI may be:

| Kind                          | Example                                    | Notes                                                                                                   |
| ----------------------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| `https`                       | `https://app.example.com/oauth/callback`   | The usual choice for a web app.                                                                          |
| Loopback `http`               | `http://127.0.0.1/callback`                | Only on `127.0.0.1`, `[::1]` or `localhost`. *Any port matches*, so register it without one.           |
| Private-use scheme            | `com.example.app:/oauth/callback`          | For desktop and mobile apps. Tape refuses `javascript`, `data`, `file`, `blob` and similar schemes.      |

A redirect URI must contain no credentials and no fragment, be in canonical form, and be at most 2048 characters long. The authorization request's `redirect_uri` must match a registered one *exactly*, apart from a loopback URI's port.

In a developer connection, the **Redirect URIs** field checks each URI as you type and says why one isn't allowed. It suggests the canonical form, for example `https://example.com/callback` when you type `example.com/callback`, and adds a URI only once.

## Client authentication

The token and revocation endpoints identify the client in one of three ways. Use exactly one per request.

| Method                | For                 | How                                                                                       |
| --------------------- | ------------------- | ----------------------------------------------------------------------------------------- |
| `client_secret_basic` | Confidential client | HTTP Basic authentication, with the client ID as the username and the secret as the password. |
| `client_secret_post`  | Confidential client | `client_id` and `client_secret` in the form body.                                          |
| `none`                | Public client       | `client_id` in the form body. PKCE proves possession.                                      |

### General behavior

- A confidential client may use either secret method, regardless of which one it registered. This includes every developer connection.
- Tape refuses a secret sent both ways, or a body `client_id` that differs from the Basic username, with `invalid_request`.
- Tape treats a public client that sends Basic authentication with an empty password as `none`.

## Next steps

- [Authorization flow](/docs/api/oauth/authorization-flow): use your client ID to connect a user.
- [Integration guide](/docs/api/oauth/sign-in-with-tape): run a confidential client from your backend, for a "Sign in with Tape" button or a sync.
- [Capabilities](/docs/api/capabilities): choose the capabilities of a developer connection and the scopes your app requests.
- [Connect to Tape MCP](/docs/mcp/connect): how MCP clients connect, including Gemini Enterprise with a developer connection.
- [OAuth overview](/docs/api/oauth/overview): find every endpoint and credential format.
- [Personal access tokens](/docs/api/personal-access-tokens): call the API from your own code without a client.
