# Architecture

The overview and its diagram are in the [README](../README.md#architecture). This page shows the sign-in and one tool call, step by step, and the project layout. How the Worker is built is in [`workers/README.md`](../workers/README.md).

## Linking a Google account

The MCP client is the OAuth client. Google is the identity provider. The allowlist is checked before the Google token is stored and before an MCP grant is created. Until then, KV holds only the client registration and the short-lived state of the OAuth flow.

```mermaid
sequenceDiagram
  actor User
  participant Client as MCP client
  participant Worker as Worker
  participant Google as Google OAuth
  participant Store as CoachStore

  Client->>Worker: GET /mcp
  Worker-->>Client: 401 and resource metadata
  Client->>Worker: GET /.well-known/oauth-protected-resource/mcp
  Client->>Worker: GET /.well-known/oauth-authorization-server
  Client->>Worker: POST /register
  Note over Client,Worker: Or no registration. The client_id is the URL of a Client ID Metadata Document, and the Worker fetches it.
  User->>Worker: GET /authorize
  Worker-->>User: consent page
  User->>Worker: POST /authorize, Continue with Google
  Worker-->>User: redirect to Google
  User->>Google: consent, PKCE, offline access
  Google-->>User: redirect to /callback with a code
  User->>Worker: GET /callback
  Worker->>Google: exchange the code
  Worker->>Worker: check the ID token and ALLOWED_GOOGLE_EMAIL
  Worker->>Store: store the Google refresh token
  Worker-->>User: redirect to the client with the MCP authorization code
  User->>Client: GET the redirect URI with that code
  Client->>Worker: POST /token
  Worker-->>Client: MCP access token
```

A Google account that is not the allowlisted one gets a 403 page. Its Google token is revoked, and no grant is created. The MCP grant carries `{ sub, email }` only.

## One tool call

```mermaid
sequenceDiagram
  participant Client as MCP client
  participant Worker as Worker
  participant Store as CoachStore
  participant Health as Google Health API

  Client->>Worker: POST /mcp with the MCP access token
  Worker->>Worker: accept the token and the allowlist
  Worker->>Store: forward the request, without the token
  Store->>Store: createMcpHandler parses the call, register checks the input
  Store->>Store: read coach memory from SQLite
  Store->>Health: read or write, inside the request budget
  Health-->>Store: records or the new entry id
  Store-->>Worker: the tool result
  Worker-->>Client: the same response
```

A tool error is JSON `{ code, message, hint }` in the text content, with `isError` set and no structured content. The log line is the tool name, the duration and the outcome.

## Project layout

```
workers/          the server: source, tests, wrangler.jsonc
  src/            Worker, OAuth, CoachStore, Google Health client, tools, prompts
  test/           vitest, including the frozen contract fixtures
docs/             architecture, tools, product brief and the capability contract
plans/            the original implementation plan, kept as history
NOTICE            Apache-2.0 attribution for the adapted Google Health client
```
