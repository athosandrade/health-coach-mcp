<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/cover-dark.png">
  <img src=".github/assets/cover-light.png" alt="health-coach-mcp: Google Health data and memory for AI assistants" width="1280">
</picture>

# health-coach-mcp

A remote [MCP](https://modelcontextprotocol.io) server, for one person, that lets an AI assistant act as a health and fitness coach over Google Health data (Fitbit or Pixel Watch).

## Status

It runs on Cloudflare Workers (Free plan) and is in use. An MCP client such as Claude or ChatGPT connects to it as a custom connector. The server is single-user: one Google account, named in configuration, is allowed to sign in.

The assistant does the talking. The server does the arithmetic: baselines, deltas, adherence and coverage, so the model is not handed a raw heart-rate series and asked to invent a week. Medical limits travel with the data. The server does not diagnose, and it does not suggest starting, stopping or dosing a medication or a supplement.

## Features

- **Recovery, training, food and the week.** Morning readiness against your own recent nights, a day's workouts, a day's food log, an ISO week against the week before and the 28 days before that, and a series of one metric.
- **Coach memory.** Profile, versioned targets (kcal, protein, weekly sessions), health history, lab results, preferences and notes the coach can search.
- **Logging back to Google Health.** Add one food entry or one completed workout the band did not record, and delete one entry this server created, or every entry it created on a day. A logged workout stays a separate record from the band's; when they overlap in time the result says so.
- **Prompts and guardrails.** Four prompts, one per coaching moment, and a `coach://guardrails` resource the answers are told to follow.
- **Your account only.** Google sign-in is checked against an allowlist. Anyone else is refused, and nothing of that sign-in is stored.

## Quick start

This runs the server on your machine. Wrangler requires Node `>=22.12.0`. You also need a Google OAuth client of type **Web application**, with the authorized redirect URI `http://localhost:8788/callback`. Step 1 of [Deploy your own instance](#deploy-your-own-instance) has the Google settings, which a local run needs too.

```bash
git clone https://github.com/athosandrade/health-coach-mcp.git
cd health-coach-mcp/workers
npm ci
cp .dev.vars.example .dev.vars
```

Fill in `.dev.vars` (it is gitignored):

- `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` from that OAuth client
- `ALLOWED_GOOGLE_EMAIL`, the one account that may sign in

```bash
npm run dev
```

The MCP endpoint is `http://localhost:8788/mcp`. The [MCP Inspector](https://github.com/modelcontextprotocol/inspector) can connect to it and run the OAuth flow in the browser:

```bash
npx @modelcontextprotocol/inspector@latest
```

## Usage

### Deploy your own instance

From `workers/`, after `npx wrangler login` in the Cloudflare account where the Worker should live. You need your own Google Cloud project and OAuth client, your own KV namespace, and the one Google account that may sign in. This repository does not include a Cloudflare account id, a Google project id, a real KV namespace id, or an account address.

The committed KV id in `wrangler.jsonc` is a placeholder, so tests and `wrangler types` have a value. Replace it with the id of the namespace you create. Do not commit a real id if you do not want it public.

1. In Google Cloud console, create an OAuth client of type **Web application**.
   - Authorized redirect URI: `https://<worker host>/callback`. On `workers.dev` the host is `<worker name>.<your subdomain>.workers.dev`, and `npm run deploy` prints it.
   - For local runs, also `http://localhost:8788/callback`
   - While the consent screen is in **Testing**, add the account as a test user. Google expires refresh tokens of Testing apps after 7 days.
   - Enable the Google Health API scopes the server requests, including the two write scopes. They are listed in [Data and privacy](#data-and-privacy).
2. Create a KV namespace and set its id on the `OAUTH_KV` binding in `wrangler.jsonc`:
   ```bash
   npx wrangler kv namespace create OAUTH_KV
   ```
3. Set the three secrets:
   ```bash
   npx wrangler secret put GOOGLE_CLIENT_ID
   npx wrangler secret put GOOGLE_CLIENT_SECRET
   npx wrangler secret put ALLOWED_GOOGLE_EMAIL
   ```
4. Deploy:
   ```bash
   npm run deploy
   ```

`HCM_TZ` in `wrangler.jsonc` is the IANA zone that defines a day (default `America/Sao_Paulo`). `Local` and unknown names are rejected.

### Connect a client

Add `https://<worker host>/mcp` as a custom connector in the MCP client. The client registers itself; you do not give it the Google client id.

### Tools and prompts

The server registers 22 tools, four prompts and one resource. [`docs/TOOLS.md`](docs/TOOLS.md) describes each one.

| Group | Tools |
|---|---|
| Reachability | `server_info`, `google_account_status` |
| Coach memory | 11 tools for the profile, targets, health history, lab results, preferences and notes |
| Coaching moments | `morning_briefing`, `workout_review`, `nutrition_day`, `weekly_report`, `metric_series` |
| Logging to Google Health | `nutrition_log_add`, `nutrition_log_delete`, `exercise_log_add`, `exercise_log_delete` |

## Architecture

One Cloudflare Worker. The OAuth provider sits in front of MCP. Coach memory and the Google link live in one Durable Object with SQLite. OAuth clients, grants and hashed MCP tokens live in KV. The Google refresh token does not.

```mermaid
flowchart LR
  client[MCP client]
  worker[Worker]
  oauth[workers-oauth-provider]
  kv[(KV OAUTH_KV)]
  store[CoachStore Durable Object SQLite]
  google[Google OAuth]
  health[Google Health API]

  client -->|HTTPS /mcp| worker
  worker --> oauth
  oauth --> kv
  worker -->|code exchange, revocation| google
  worker -->|fetch, no MCP token| store
  worker -->|Google link at sign-in| store
  store -->|createMcpHandler| store
  store -->|access token renewal| google
  store --> health
```

`createMcpHandler` runs inside `CoachStore`, so a tool reads SQLite directly. The Worker isolate only checks the caller and forwards the request. Google Health calls share one request budget for that HTTP request.

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md): the sign-in and one tool call, step by step.
- [`workers/README.md`](workers/README.md): how the Worker is built, including the Free-plan limits.
- [`docs/CAPABILITY.md`](docs/CAPABILITY.md): the tool contract.
- [`docs/PRODUCT-BRIEF.md`](docs/PRODUCT-BRIEF.md): the product context.

## Data and privacy

One person. `ALLOWED_GOOGLE_EMAIL` is the only Google account that may finish sign-in or call `/mcp`. The check runs again on every MCP request and when an MCP token is refreshed. Another account is shown a refusal page; its Google token is revoked and nothing is saved. The pages never name the allowed account.

Scopes requested at Google sign-in (`GOOGLE_SIGN_IN_SCOPES` in `workers/src/google.ts`):

- `openid` and `email`, to identify the account and check the allowlist
- `googlehealth.activity_and_fitness.readonly`
- `googlehealth.health_metrics_and_measurements.readonly`
- `googlehealth.sleep.readonly`
- `googlehealth.nutrition.readonly`
- `googlehealth.nutrition.writeonly`, for `nutrition_log_add` and `nutrition_log_delete`
- `googlehealth.activity_and_fitness.writeonly`, for `exercise_log_add` and `exercise_log_delete`

What is stored where:

| Place | What |
|---|---|
| `CoachStore` (Durable Object SQLite) | Profile, targets, health items, labs, preferences, notes, the `daily_metrics` cache, the Google account link (including the refresh token and the current access token), and, for each food entry and workout this server created, its id, its Google account id, its local day and its creation time |
| `OAUTH_KV` | OAuth clients, grants and hashed MCP tokens. Not the Google refresh token |
| Google Health | The user's health data. This server reads it, and writes only the food entries and workouts its tools create |

The cache of daily values is disposable: the source of truth for those numbers is Google Health. A sign-in of a different Google account clears that cache. Coach memory stays; it is the person's, not the band account's. Food and workout rows stay too, and count again only when their account is linked.

A public home page at `/` and a privacy policy at `/privacy` are served without sign-in, for the Google OAuth consent screen. They do not include health data.

## Limits

- **One user.** One allowlisted Google account, with no support for more.
- **Workers Free plan.** The design is sized for it: one SQLite-backed Durable Object and one KV namespace. [Workers Free plan](workers/README.md#workers-free-plan) covers CPU, subrequests, Google Health rate limits, and what a large call does when it runs out of requests. Some points are [not measured on the deploy yet](workers/README.md#not-verified-on-the-free-plan).
- **Writes to Google Health.** The four log tools rest on Google's documentation only. No real call has tested their request shapes.
- **Logged entries.** An entry cannot be changed: delete it and add it again. It can be dated at most 30 days back.
- **Requests at the same time.** They are not ordered, so the same food or workout sent in two requests is logged twice.

The full list is in [Known limits](workers/README.md#known-limits).

## Development and tests

From `workers/`:

```bash
npm test
npm run typecheck
```

The tests run in workerd. They mock every Google call and use synthetic values. Nothing calls Google or Cloudflare. GitHub Actions runs both commands on each pull request and on each push to `main`.

`test/fixtures/go-tools-list.json` and `test/fixtures/go-prompts.json` are a frozen snapshot of the former Go server. They are the source of truth for the parity tests. The repository does not regenerate them.

The tests do not cover the real Google Health API or the deployed Worker.

The folders of the repository are in [Project layout](docs/ARCHITECTURE.md#project-layout).

## License

MIT, see [LICENSE](LICENSE). The adapted files below keep their own license.

`workers/src/googlehealth/client.ts` and `workers/src/googlehealth/datatypes.ts` are adapted from [google-health-cli](https://github.com/Google-Health-API/google-health-cli), Copyright 2026 Google LLC, Apache License 2.0. Those files keep the original license header. [`NOTICE`](NOTICE) lists them.
