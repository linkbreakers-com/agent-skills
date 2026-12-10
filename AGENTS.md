# AGENTS.md

Instructions for AI coding agents integrating with Linkbreakers.

Linkbreakers is lead capture infrastructure for the physical world. Every QR code or link runs a **workflow** (forms, conditions, password gates, multi-link pages, contact cards, redirects, opening a PDF, image or video) that turns an anonymous scan into an identified **visitor** carrying the attributes the business chose to collect. Leads leave through the REST API, webhooks, five SDKs, a CLI and an MCP server.

## Pick a surface

| You are | Use |
| --- | --- |
| An assistant acting for a user in their workspace | MCP server `https://mcp.linkbreakers.com` (OAuth, no token handling; API tokens are refused) |
| Writing application code | An SDK, or REST directly |
| Writing shell scripts or CI jobs | The `linkbreakers` CLI |
| Asked to create a link or QR code and there is no token yet | `npx -y linkbreakers-cli signup --email <the user's email>`: a workspace and a token in one command |
| Asked to shorten, track or replace the links in a message (SMS, email, chat) | One call: `POST /v1/links/shorten-text`, CLI `echo "$MSG" \| npx -y linkbreakers-cli shorten`, MCP `links_shorten_text`. Never one create call per URL (see `shorten-links-in-messages`) |
| Answering questions about the product | Docs MCP `https://linkbreakers.com/mcp` or `https://linkbreakers.com/llms.txt` |

All surfaces call the same API, so capabilities match.

## REST API

- Base URL: `https://api.linkbreakers.com` (all paths start with `/v1/`)
- OpenAPI 3 spec: https://api.linkbreakers.com/internal/openapi/api/v1/api.swagger.json
- Reference: https://linkbreakers.com/help/api
- Auth: `Authorization: Bearer <workspace token>`. Workspace tokens work on the REST API, the SDKs and the CLI, not on the MCP server. Users with an account create tokens at https://app.linkbreakers.com/workspace/dashboard/api-tokens. With no account, `npx -y linkbreakers-cli signup --email <email>` creates a workspace and its token in one step (see CLI). Secret keys (`WORKSPACE_TOKEN_KEY_TYPE_SECRET`) have full access and belong on servers only; publishable keys (`WORKSPACE_TOKEN_KEY_TYPE_PUBLISHABLE`) have limited access for browser use.
- JSON fields are camelCase. Enums are full prefixed strings (`EVENT_ACTION_FORM_SUBMIT`, `KIND_EXIT`).
- Lists paginate with `pageSize` and `pageToken`; follow `nextPageToken`.

Read the OpenAPI spec before calling an endpoint you have not used. Do not guess endpoints or fields.

## Core model

- **Link**: the core object. Owns the workflow, the analytics and the QR code. `entrypoint` is the short URL; `qrcodeSignedUrl` is an expiring image URL (re-resolve, never persist). The redirect destination lives on the link's `EVENT_ACTION_CLIENT_REDIRECT` workflow step, not on the link.
- **Workflow step**: a node in the link's graph. New links start with an entry step (`EVENT_ACTION_LINK_VISIT`) connected to a redirect exit step. Atomic steps have one branch `next`; composite steps have one branch per option plus `else`; exit steps have none. Connect with `PUT /v1/links/{linkId}/workflow-steps/{stepId}/branches/{branchId}/connection`, then always `GET .../workflow-steps/validate`.
- **Visitor**: a person resolved across scans. Reserved fields `$email`, `$phone`, `$firstName`, `$lastName`; any other key is a typed custom attribute.
- **Event**: one scan, with traces of the steps it went through and its journey progress.
- **Custom domain**: white-label hostname for links; must reach `STATUS_ACTIVE` before use.
- **Bulk edits**: the same workflow step on up to 50 links (`POST /v1/workflow-steps/bulk-insert`) or the same page look (`POST /v1/page-themes/bulk-update`) in one call, links named by id or short link, each succeeding or failing on its own. Never loop one call per link (see `build-lead-capture-workflow`).
- **Shorten a message**: `POST /v1/links/shorten-text` takes `text` (plain text, Markdown or HTML, up to 100,000 characters) and returns it with every `http(s)` address replaced by a short link, plus `links[]` (`originalUrl`, `shortUrl`, `linkId`, `reused`) and `skipped[]` (`originalUrl`, `reason`, `message`). Punctuation stays outside the links; the workspace's own short links are left alone; the same address in the same `campaign` reuses its link. `recipient` (email, phone with country code, or your own id) gives that person links of their own, and a click identifies the visitor as them. `workflowFromLinkId` or `workflow` puts a copy of a workflow in front of every new link. Up to 50 distinct addresses (10 with a workflow). No QR code is made. Node `linksServiceShortenText`, Python `links_service_shorten_text`, Rust `links_api::links_service_shorten_text`, Go `LinksAPI.LinksServiceShortenText`, MCP `links_shorten_text` (see `shorten-links-in-messages`).
- **Contact tool**: a CRM or email marketing tool (HubSpot, Salesforce, Zoho CRM, Pipedrive, Freshsales, Mailchimp, Klaviyo, Brevo, MailerLite, Kit, Loops, Customer.io, Bird) connected once per workspace (`/v1/integrations/contacts`); identified visitors are then synced into it as contacts (see `sync-leads-to-crm`).
- **Agent**: an AI chat persona of the workspace (role, tone, guardrails) that talks to visitors in an `EVENT_ACTION_CHAT_BOT` step and answers from its knowledge items: Markdown, a web page read from its URL (one page per item), or a PDF or image of the media library (`/v1/agents`, `/v1/agents/{agentId}/knowledge-items`).
- **Media**: a PDF, image or MP4 video in the workspace's media library (`/v1/media`), counted against the plan's storage. An `EVENT_ACTION_OPEN_MEDIA` exit step opens one when a visitor scans (`POST /v1/links/open-media` creates such a link). Images of at most 3 MB can also be QR code logos and page theme covers, badges or footer logos. A media item's file can be replaced in place (`POST /v1/media/{id}/replace-uploads`, `POST /v1/media/{id}/replace:import`), keeping its id so its uses follow; QR code logos keep their own copy and are detached.

## SDKs

| Language | Install | Package |
| --- | --- | --- |
| TypeScript / JavaScript | `npm install linkbreakers` | [npm `linkbreakers`](https://www.npmjs.com/package/linkbreakers) |
| Python | `pip install linkbreakers` | [PyPI `linkbreakers`](https://pypi.org/project/linkbreakers/) |
| Go | `go get github.com/linkbreakers-com/linkbreakers-go` | Go module |
| Java | Maven `com.linkbreakers:linkbreakers-sdk` | Maven Central |
| Rust | `cargo add linkbreakers` | [crates.io `linkbreakers`](https://crates.io/crates/linkbreakers) |

SDKs are generated from the OpenAPI spec; methods are named `<service>Service<Operation>` (for example `linksServiceCreate`, `visitorsServiceIdentify`). Pass the token as `accessToken` (TypeScript) or `access_token` (Python), not `apiKey`.

```ts
import { Configuration, LinksApi } from 'linkbreakers';

const links = new LinksApi(new Configuration({
  accessToken: process.env.LINKBREAKERS_TOKEN,
  basePath: 'https://api.linkbreakers.com',
}));
const { link, workflowSteps } = await links.linksServiceCreate({
  createLinkRequest: { destination: 'https://example.com' },
});
const { items } = await links.linksServiceRenderQrcodeImages({
  id: link!.id!,
  linksServiceRenderQrcodeImagesBody: { items: [{}] }, // items[0].imageUrl: the QR image, signed, expires
});
```

## CLI

```bash
npx -y linkbreakers-cli signup --email you@example.com   # no account: a workspace and its token, saved
npx -y linkbreakers-cli links create --destination https://example.com --name "My first link"
echo "Book here: https://example.com/booking." | npx -y linkbreakers-cli shorten   # every link in a message, shortened (--recipient, --campaign, --workflow-from, --json)
npx -y linkbreakers-cli links render-qrcode-images --id <link id> --items '[{}]' --format QRCODE_RENDER_FORMAT_PNG   # the QR image
npx -y linkbreakers-cli visitors list --page-size 50
npx -y linkbreakers-cli analytics get-top-links
```

Every API operation is a command, `linkbreakers <service> <operation>`, generated from the OpenAPI spec; `--help` lists its flags and `--data` takes a JSON body. `signup` emails the person a link and a code to claim the workspace; the link and code go only to that inbox, never to you, so ask for the person's real address and tell them to open the email; unclaimed, the workspace is deleted after 24 hours. The free plan includes 5 links a month. A QR scan adds `lbsrc=qrcode` to the destination and a direct click does not, so the destination's own analytics can tell scans from clicks. With an existing account, use `linkbreakers auth set-token --token <token>` or `LINKBREAKERS_TOKEN` instead. Docs: https://linkbreakers.com/cli and https://github.com/linkbreakers-com/linkbreakers-cli

## MCP

- Product: `https://mcp.linkbreakers.com`, Streamable HTTP, OAuth 2.1. It does not accept dashboard API tokens (it answers `API tokens are not accepted by the MCP server; connect with OAuth`); the only other credential it takes is the token from anonymous agent registration (https://linkbreakers.com/auth.md). Configure it with the plain URL and no `Authorization` header. Claude Code: `claude mcp add --transport http linkbreakers https://mcp.linkbreakers.com`. Tool names are snake_case (`links_create`, `workflow_steps_create`, `workflow_steps_connect`, `workflow_steps_validate`, `visitors_list`, `domains_verify`, ...).
- Docs: `https://linkbreakers.com/mcp`, no auth.

## Rules for agents

1. Never invent endpoints, fields, enum values or ids. Read the OpenAPI spec or call a list endpoint.
2. Never put a secret workspace token in client-side code, a repository, or an MCP config. Read it from the environment.
3. After changing a workflow, run validate and fix every issue before reporting success.
4. Do not persist `qrcodeSignedUrl`; it expires.
5. Visitors are personal data. Fetch only what the task needs.
6. Deleting a link, domain or visitor is irreversible and breaks printed QR codes. Confirm with the user first.

## Skills in this repository

Task-level playbooks live in [`skills/`](skills/). Install them with `npx skills add linkbreakers-com/agent-skills`. The machine-readable index of every Linkbreakers agent surface is [`discovery.json`](discovery.json).

## Working on this repository

- `discovery.json` `skills[]` is generated from `skills/*/SKILL.md`. After adding, renaming or editing a skill's frontmatter run `node scripts/build-discovery.mjs` and commit the result. CI fails if it is stale.
- Every `SKILL.md` needs `name` (matching its folder) and `description` frontmatter.
- `discovery.json` is read at runtime by https://linkbreakers.com. Do not rename or remove its fields.
