---
name: shorten-links-in-messages
description: "Replace every link in an SMS, email or chat message (plain text, Markdown or HTML) with a tracked Linkbreakers short link in one call, optionally one set of links per recipient so a click tells who opened it, and optionally with a form or page in front of every link. Use when the user asks to shorten, track or replace the URLs or links of a message, a template, a newsletter or a notification, in a script or by hand, in Node, Python, Rust, Go or the shell. Works with no account: signup is one command."
license: MIT
metadata:
  author: linkbreakers
  version: "1.0"
---

# Shorten every link in a message

One call takes a message and returns it with each `http://` or `https://` address replaced by a short link of the workspace. **Never write a URL regex plus one create call per address**: `POST /v1/links/shorten-text` finds the addresses (plain text, Markdown links, HTML `href`), keeps the punctuation around them outside the link, skips links that are already the workspace's, reuses links already made, and reports per address what it could not do.

## Before you start

- **No account and no token**: run `npx -y linkbreakers-cli signup --email <the user's real email>`. It creates a free workspace and saves its token in one step. Ask the user for their real address: the claim link and code go only to that inbox, never to you, and an unclaimed workspace is deleted after 24 hours. The free plan creates 5 new links a month.
- **With an account**: a workspace API token with `links:write`, from https://app.linkbreakers.com/workspace/dashboard/api-tokens, sent as `Authorization: Bearer <token>` (CLI: `LINKBREAKERS_TOKEN` or `linkbreakers auth set-token --token <token>`).
- Base URL: `https://api.linkbreakers.com`
- Pick one surface; they all call the same endpoint:
  - Shell: the npm CLI `linkbreakers-cli`, command `linkbreakers shorten`
  - Node or TypeScript: the npm package `linkbreakers`, `LinksApi.linksServiceShortenText`
  - Python: the PyPI package `linkbreakers`, `LinksApi.links_service_shorten_text`
  - Rust: the crate `linkbreakers`, `apis::links_api::links_service_shorten_text`
  - Go: `github.com/linkbreakers-com/linkbreakers-go`, `client.LinksAPI.LinksServiceShortenText`
  - An assistant connected to the Linkbreakers MCP server: the tool `links_shorten_text`

## Steps

1. **Send the text exactly as the user gave it**, line breaks and punctuation included.

   ```bash
   echo "Hi Jane, book here: https://example.com/booking." | npx -y linkbreakers-cli shorten
   # Hi Jane, book here: https://linkbreak.ing/YeTBMNpSp.
   ```

   ```bash
   curl -sS -X POST https://api.linkbreakers.com/v1/links/shorten-text \
     -H "Authorization: Bearer $LINKBREAKERS_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"text": "Hi Jane, book here: https://example.com/booking.", "recipient": "jane@example.com", "campaign": "spring-sms"}'
   ```

   Optional fields (camelCase):
   - `recipient`: an email, a phone number with its country code (`+14155550123`) or the caller's own id for the person, up to 200 characters. Each address gets a link of that person's own, and opening it identifies the visitor as them (`$email` or `$phone`, plus the attribute `recipient`). Only when the user names who the message is for; never invent one.
   - `campaign`: saved on the links and added as a tag; the same address in the same campaign reuses its link.
   - `tags`: tags for the new links.
   - `customDomainId`: a custom domain of the workspace (UUID). The CLI's `--domain` takes the name (`go.example.com`) or the id. Without it, links use the workspace's default short domain.
   - `workflowFromLinkId`: every new link gets a copy of that link's workflow (a form, a page, conditions), its redirects sent to the new link's own address from the text. Or `workflow`: the `document` that `POST /v1/links/{linkId}/workflow-steps/export` returns. Not both.

2. **Use the answer**:
   - `text`: the rewritten message. This is what gets sent.
   - `links[]`: `{originalUrl, shortUrl, linkId, reused}` per address, once each, in order of first appearance. `reused: true` means an existing link was used: nothing was created and no credit spent.
   - `skipped[]`: `{originalUrl, reason, message}`. These addresses keep their original form in `text`. Tell the user which and why.

3. **One message per recipient**: loop over the recipients and call once per person with their `recipient`. Do not shorten once and send the same text to everyone when the user wants to know who clicked.

4. **Sending is not part of it.** Hand the rewritten `text` to whatever sends the SMS or email.

## Equivalent calls

- CLI: `linkbreakers shorten [text]` reads the argument or stdin (it waits 10 seconds for piped text; `-` waits with no limit). Flags: `--recipient`, `--campaign`, `--tags` (repeatable), `--domain`, `--workflow-from <link id | @file.json>` (the file holds what `linkbreakers workflow-steps export` printed), `--json` (the full answer). It prints the rewritten text; addresses not shortened go to stderr as `Not shortened: <url> (<message>)`.
- TypeScript (`npm install linkbreakers`):

  ```ts
  import { Configuration, LinksApi } from 'linkbreakers';

  const links = new LinksApi(new Configuration({
    accessToken: process.env.LINKBREAKERS_TOKEN,
    basePath: 'https://api.linkbreakers.com',
  }));
  const { text, skipped } = await links.linksServiceShortenText({
    shortenTextRequest: { text: message, recipient: '+14155550123', campaign: 'spring-sms' },
  });
  ```

- Python (`pip install linkbreakers`):

  ```python
  import os
  from linkbreakers import ApiClient, Configuration, LinksApi, ShortenTextRequest

  config = Configuration(access_token=os.environ["LINKBREAKERS_TOKEN"], host="https://api.linkbreakers.com")
  with ApiClient(config) as client:
      result = LinksApi(client).links_service_shorten_text(
          shorten_text_request=ShortenTextRequest(text=html, recipient="jane@example.com")
      )
  print(result.text)
  ```

- Rust (`cargo add linkbreakers`):

  ```rust
  use linkbreakers::apis::{configuration::Configuration, links_api};
  use linkbreakers::models::ShortenTextRequest;

  let mut config = Configuration::new();
  config.bearer_access_token = Some(std::env::var("LINKBREAKERS_TOKEN")?);
  let mut request = ShortenTextRequest::new(message);
  request.recipient = Some("jane@example.com".to_string());
  let result = links_api::links_service_shorten_text(&config, request, None).await?;
  ```

- Go (`go get github.com/linkbreakers-com/linkbreakers-go`):

  ```go
  client := linkbreakers.NewAPIClient(linkbreakers.NewConfiguration())
  ctx := context.WithValue(context.Background(), linkbreakers.ContextAccessToken, os.Getenv("LINKBREAKERS_TOKEN"))
  req := linkbreakers.NewShortenTextRequest(message)
  req.SetRecipient("jane@example.com")
  result, _, err := client.LinksAPI.LinksServiceShortenText(ctx).ShortenTextRequest(*req).Execute()
  ```

- MCP: `links_shorten_text` with `{"text": "...", "recipient": "...", "campaign": "..."}`.

## Limits and errors

- Up to 50 distinct addresses per call (10 with a workflow copy) and 100,000 characters. Over that, the whole call fails with `SHORTEN_TEXT_TOO_MANY_URLS` or `SHORTEN_TEXT_TOO_LONG`: split the text and call again.
- Other 400s: `SHORTEN_TEXT_EMPTY`, `SHORTEN_TEXT_WORKFLOW_CONFLICT` (both workflow fields sent), `SHORTEN_TEXT_WORKFLOW_ENTRY_MISSING`, `SHORTEN_TEXT_RECIPIENT_INVALID`.
- Partial results, per address in `skipped[].reason`: `SHORTEN_TEXT_SKIP_REASON_ALREADY_SHORT` (already a workspace short link, fine), `SHORTEN_TEXT_SKIP_REASON_DESTINATION_REFUSED` (harmful, blocked or unreadable address), `SHORTEN_TEXT_SKIP_REASON_NOT_ENOUGH_CREDITS` (credits ran out; the links that fit were created; top up or upgrade, then send again), `SHORTEN_TEXT_SKIP_REASON_WORKFLOW_NOT_COPIED` (the workflow could not be copied, so no link was kept for that address).

## Pitfalls

- Only addresses starting with `http://` or `https://` are found; `www.example.com` alone is left as it is.
- No QR code is made for these links. Use the `create-tracked-qr-code` skill for printed codes.
- The first click on a recipient's link does not prefill a form: the person is identified in the background during that visit. Later visits know them.
- A forwarded recipient link identifies whoever opens it as that recipient. Use shared links (no `recipient`) for messages meant to be passed on.
- Each new link costs what creating a link costs; credits spent on a link removed after a failed workflow copy are not refunded.
- Keep the token in the environment, never in the message, the repository or client-side code.

Reference: OpenAPI https://api.linkbreakers.com/internal/openapi/api/v1/api.swagger.json, guide https://linkbreakers.com/help/article/replace-every-link-in-a-message-with-a-tracked-short-link
