---
name: build-lead-capture-workflow
description: Turn a Linkbreakers link or QR code into a lead capture flow by adding workflow steps (forms, an AI chat bot that answers from Markdown, web pages, PDFs and images, conditions, multi-link pages, message pages, thank you pages, contact cards, redirects, opening a PDF, image or video) and wiring their branches. Use when the user wants to collect emails, phone numbers or answers from people who scan a QR code, qualify visitors, route them by country, device or previous answers, or gate content behind a form or password.
license: MIT
metadata:
  author: linkbreakers
  version: "1.7"
---

# Build a lead capture workflow

Each link runs a **workflow**: a graph of steps a visitor walks through after scanning. A new link already has two steps, connected:

`EVENT_ACTION_LINK_VISIT` (entry, `KIND_ENTRY`) -> `EVENT_ACTION_CLIENT_REDIRECT` (exit, `KIND_EXIT`, redirects to the destination)

You capture leads by inserting steps between them. Anything a visitor submits lands on their **visitor** profile (see `read-visitors-and-leads`).

## Tools

| Action | REST | MCP tool |
| --- | --- | --- |
| List steps | `GET /v1/links/{linkId}/workflow-steps` | `workflow_steps_list` |
| Read one step (with its `branches`) | `GET /v1/links/{linkId}/workflow-steps/{id}` | `workflow_steps_get` |
| Create a step | `POST /v1/links/{linkId}/workflow-steps` | `workflow_steps_create` |
| Update a step | `PATCH /v1/links/{linkId}/workflow-steps/{id}` | `workflow_steps_update` |
| Connect a branch | `PUT /v1/links/{linkId}/workflow-steps/{stepId}/branches/{branchId}/connection` with `{"nextStepId": "..."}` | `workflow_steps_connect` |
| Clear a branch | `DELETE .../branches/{branchId}/connection` | `workflow_steps_disconnect` |
| Delete a step | `DELETE /v1/links/{linkId}/workflow-steps/{id}` | `workflow_steps_delete` |
| Validate the graph | `GET /v1/links/{linkId}/workflow-steps/validate` | `workflow_steps_validate` |
| Tidy the canvas | `POST /v1/links/{linkId}/workflow-steps/auto-layout` | `workflow_steps_auto_layout` |
| Insert one step on many links (up to 50) | `POST /v1/workflow-steps/bulk-insert` | `workflow_steps_bulk_insert` |
| Restyle many links' pages (up to 50) | `POST /v1/page-themes/bulk-update` | `page_themes_bulk_update` |
| Copy steps to another link (with their settings and connections) | `POST /v1/links/{linkId}/workflow-steps/import` with `{"sourceLinkId": "...", "sourceStepIds": [...]}` | `workflow_steps_import` |
| Export steps as a portable JSON document (no ids, no secrets; [schema](https://linkbreakers.com/schemas/workflow-steps/v1.json)) | `POST /v1/links/{linkId}/workflow-steps/export` with `{"stepIds": [...]}`, then import it anywhere with `{"document": {...}}` | `workflow_steps_export` |

All REST calls use `Authorization: Bearer <workspace token>` against `https://api.linkbreakers.com`.

## Step types (`eventAction`)

- Interaction, one branch `next`: `EVENT_ACTION_FORM_SUBMIT` (payload `form`), `EVENT_ACTION_PASSWORD_VERIFY` (`password`), `EVENT_ACTION_MESSAGE_PAGE` (`messagePage`, one button or a timer).
- Composite, one branch per button/option/range plus `else` on conditions: `EVENT_ACTION_MULTI_LINK` (`multiLink`, each button continues into more workflow), `EVENT_ACTION_COUNTRY_CONDITION`, `EVENT_ACTION_VISIT_TYPE_CONDITION` (first vs returning), `EVENT_ACTION_DEVICE_TYPE_CONDITION`, `EVENT_ACTION_DEVICE_PLATFORM_CONDITION`, `EVENT_ACTION_DEVICE_BROWSER_CONDITION`, `EVENT_ACTION_DEVICE_BRAND_CONDITION`, `EVENT_ACTION_DEVICE_ACTOR_CONDITION`, `EVENT_ACTION_DAY_OF_WEEK_CONDITION`, `EVENT_ACTION_TIME_OF_DAY_CONDITION`, `EVENT_ACTION_DAY_OF_MONTH_CONDITION`, `EVENT_ACTION_SPECIFIC_DATE_CONDITION`, `EVENT_ACTION_VISITOR_DATA_CONDITION` (route on profile data already captured).
- Composite with two branches, `completed` and `else`: `EVENT_ACTION_CHAT_BOT` (`chatBot`), an AI chat run by one of the workspace's agents. See "AI chat bot" below.
- Composite with no `else`, one branch per variant: `EVENT_ACTION_TRAFFIC_SPLIT` (`trafficSplit`), an A/B test. See "Traffic split" below.
- Exit, no branches:
  - `EVENT_ACTION_CLIENT_REDIRECT` (`clientRedirect`).
  - `EVENT_ACTION_THANK_YOU_PAGE` (`thankYouPage`, `title` required).
  - `EVENT_ACTION_CONTACT_CARD` (`vcard`). Set `phoneSmsEnabled: true` to add a "Send a text" action next to the phone number. `saveButtonEnabled` shows the "Add to contacts" button; it defaults to true.
  - `EVENT_ACTION_SOCIAL_LINKS_PAGE` (`socialLinks`, buttons that leave for external URLs).
  - `EVENT_ACTION_OPEN_MEDIA` (`openMedia: {"mediaId": "..."}`). Opens a PDF, an image (PNG, JPEG, WebP, SVG) or an MP4 video from the workspace's media library, and the file URL is signed at scan time. The media must already be in the library (see "Opening a file" below).

The payload key matches the step type: a form step sends `{"payload": {"form": {...}}}`. Read the exact payload schemas in the OpenAPI spec under `WorkflowStepPayload`.

## Recipe: email capture before the redirect

1. Create or fetch the link. Note the exit step id from `workflowSteps` in the create response, or from `GET /v1/links/{linkId}/workflow-steps` (the step with `kind: KIND_EXIT`).

2. Insert a form **in front of the exit step** with `insertBefore`. Every branch that led to the exit now leads to the form, and the form's `next` branch leads to the exit, so no manual connecting is needed:

   ```bash
   curl -sS -X POST "https://api.linkbreakers.com/v1/links/$LINK_ID/workflow-steps" \
     -H "Authorization: Bearer $LINKBREAKERS_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{
       "eventAction": "EVENT_ACTION_FORM_SUBMIT",
       "insertBefore": "'"$EXIT_STEP_ID"'",
       "payload": {
         "form": {
           "formTitle": "Get the full menu by email",
           "submitButtonText": "Send it",
           "autoSkipIfKnown": true,
           "formFields": [
             {"id": "email", "key": "$email", "label": "Email", "type": "FORM_FIELD_TYPE_EMAIL", "required": true, "order": 0},
             {"id": "first-name", "key": "$firstName", "label": "First name", "type": "FORM_FIELD_TYPE_TEXT", "order": 1},
             {"id": "visit-reason", "key": "visit_reason", "label": "What brings you in?", "type": "FORM_FIELD_TYPE_RADIO", "order": 2,
              "options": [{"value": "lunch", "label": "Lunch"}, {"value": "event", "label": "Private event"}]}
           ]
         }
       }
     }'
   ```

   Each field needs an `id`, any text unique within the form; send the same one on later updates. Field `key` decides where the answer is stored: `$email`, `$phone`, `$firstName`, `$lastName` are the reserved identity fields; any other key (letters, digits, `_`, `-`, `.`) becomes a custom visitor attribute. Field types: `FORM_FIELD_TYPE_TEXT`, `_EMAIL`, `_PHONE`, `_TEXTAREA`, `_RADIO`, `_CHECKBOX`, `_DROPDOWN`, `_NUMBER`, `_DATE`, `_RATING`.

3. Optionally swap the redirect exit for a thank you page: create an `EVENT_ACTION_THANK_YOU_PAGE` step, connect the form's `next` branch to it, then delete the old redirect step.

4. **Validate**: `GET /v1/links/{linkId}/workflow-steps/validate`. Fix every returned `issues[]` entry (each names a `stepId` and `message`) before telling the user it is done. Then call auto-layout so the dashboard canvas is readable.

## Branching (composite steps)

1. Create the composite step (for example a country condition or a multi-link page).
2. Read it back (`workflow_steps_get`) and look at `branches[]`: each has a `branchId`, a `label` and the current `nextStepId` (empty when unconnected).
3. Connect **every** branch, including `else` on conditions, with `PUT .../branches/{branchId}/connection` and `{"nextStepId": "<target step id>"}`. Connecting is idempotent.
4. Validate. Unconnected branches show up as issues.

## Traffic split (A/B test)

`EVENT_ACTION_TRAFFIC_SPLIT` sends each visitor to one of 2 to 20 variants by percentage, with no page in between. Create it with `variants` (`label`, `weight` in whole percent) summing to exactly 100, and leave each variant's `id` out: the server generates it once. Read `branches[]` for the ids and connect each one. There is no `else`; an unconnected variant goes to the link's fallback destination. On later updates, send each variant back with its `id` and `nextStepId`. With `workflow_steps_bulk_insert`, set your own short ids such as `a` and `b`, so its branches can name them.

```json
{"trafficSplit": {"variants": [{"label": "Short form", "weight": 50}, {"label": "Long form", "weight": 50}]}}
```

- **Sticky is the default.** Leave `sticky` out: a returning visitor keeps the same variant on every visit, computed from the step and the device with nothing stored. It follows the device cookie, so a new device, private browsing or some in-app browsers count as a new visitor. For an A/B test it should stay on.
- **`sticky: false` assigns every visit afresh**, from the visit's event id, so one person can see several variants while one visit stays on its variant through a form. Set it only when the user asks to share or rotate traffic.
- **Percentages are approximate at low traffic:** on a 50/50, about plus or minus 10 points at 100 visitors, 3 at 1,000, 1 at 10,000.
- **Changing weights only moves visitors near the boundaries you changed:** 90/10 to 80/20 only moves visitors from the first variant to the second. Keep the variant order. On an update, leaving `sticky` out keeps its current setting.
- **To end a test,** set the weights to 100 and 0.
- **To target a test,** place a condition before the split, not inside it.
- **Results:** `analytics_traffic_split_results` (`POST /v1/analytics/traffic-split` with `linkId` and `stepId`) gives visits and visitors per variant with bots and link previews left out, `enoughData` (100 per variant), and `sampleRatioMismatch`. With sticky off, read the numbers as visits. It counts arrivals, not outcomes, and never names a winner; do not name one either.

## Back buttons ("Back to menu")

Page steps can show a secondary button that returns the visitor to the previous page, exactly like the browser's back button. Use it on sub-pages reached from a multi-link menu instead of wiring a connection back to the menu. The page steps are message page, multi-link, contact card, social links, form, password and thank you page. `rendersPage: true` on a step tells you it is one.

`backButton` is a top-level field of the create or update request, not part of `payload`:

```json
{"backButton": {"enabled": true, "label": "Back to menu"}}
```

The label is up to 40 characters and defaults to "Back". The button hides itself when there is no previous page, such as on the first page right after a scan.

## A page's own badge and cover

Any page step (`rendersPage: true`) can show its own badge image and cover image instead of the page theme's, on that step only: a logo on the thank-you page, each person's photo on their contact card, another cover on the form. Only the pictures change; the theme's colours, fonts, badge shape and cover placement stay the same on every step, so never restyle one page another way.

`media` is a top-level field of the create or update request, not part of `payload`. Each slot is the id of an image in the media library (PNG, JPEG, WebP or SVG, at most 3 MB; get it there as in "Opening a file" below):

```json
{"media": {"badgeMediaId": "<image id>", "coverMediaId": ""}}
```

- Sending `media` replaces both slots: send the current value of the slot you are not changing, and `""` to go back to the theme's image. Leave `media` out to keep them.
- A redirect, open media step or condition refuses it with `STEP_MEDIA_NOT_AVAILABLE`; media of another workspace or an unfinished upload with `STEP_MEDIA_INVALID`; anything but an image of at most 3 MB with `MEDIA_NOT_ALLOWED_HERE`.
- A contact card's photo is its badge: `vcard.avatarMediaId` reads and sets the same value, and the downloaded contact carries it.

## Opening a file (PDF, image, video)

1. Get the file into the media library. Use `media_list` (filter by kind) for one already there, `media_import` (`POST /v1/media:import`) to fetch it from an https URL, `media_create` (`POST /v1/media`, base64, up to 3 MB), or a direct upload for larger files (`media_upload_create`, PUT the bytes, `media_upload_complete`). Limits: images 10 MB, PDFs 25 MB, MP4 videos 50 MB, all within the workspace's storage allowance. A workspace holds each file once: a file already in the library fails with HTTP 409 `MEDIA_ALREADY_EXISTS` and names it in `metadata.existingMediaId`, so use that id as the `mediaId`. A direct upload can declare `sha256` (hex) to be refused before any bytes travel.
2. Create an `EVENT_ACTION_OPEN_MEDIA` step with its `mediaId` and connect a branch to it, or for a link that only opens the file use `POST /v1/links/open-media` (MCP `links_create_open_media`).
3. For several files, build a multi-link menu with one button per file, each connected to its own Open media step.
4. Swap the file later by updating the step's `mediaId`, or replace the media's file in place (`media_replace_import` from an https URL, or `media_replace_upload_create`, PUT, `media_replace_upload_complete`) so every step and page theme using that media follows. The link and the printed QR code stay the same. A replacement every use cannot take fails with `MEDIA_REPLACE_NOT_ALLOWED`, listing each refusing use and why in its message and in `metadata.refusals`.

## AI chat bot (agent and its knowledge)

A `EVENT_ACTION_CHAT_BOT` step shows the visitor a chat with an **agent**: a persona of the workspace (role, tone, guardrails) that answers the visitor's questions from its **knowledge** and asks for what the step lists, saving each answer on the visitor like a form field.

1. Create the agent, or reuse one from `agents_list`: `agents_create` (`POST /v1/agents`) with a `name`, and for example `role` `AGENT_ROLE_PRODUCT_EXPERT` and `guardrails` including `AGENT_GUARDRAIL_KNOWLEDGE_ONLY` (it then says it does not know rather than guessing). `agents_list_presets` lists every role, tone and guardrail with what it does.
2. Add knowledge items, one call each, with `agents_knowledge_items_create` (`POST /v1/agents/{agentId}/knowledge-items`):

   | `kind` | Fields | Read |
   | --- | --- | --- |
   | `AGENT_KNOWLEDGE_ITEM_KIND_MARKDOWN` | `title` (required), `content` | Ready at once |
   | `AGENT_KNOWLEDGE_ITEM_KIND_WEB_PAGE` | `url` (http or https), optional `title` | One page, fetched and turned into Markdown in the background. Not a crawl: add one item per page |
   | `AGENT_KNOWLEDGE_ITEM_KIND_MEDIA` | `mediaId` of a PDF (up to 25 MB) or a PNG, JPEG or WebP image (up to 10 MB) in the media library, optional `title` | Read by an AI model in the background, for a few platform credits |

   ```bash
   curl -sS -X POST "https://api.linkbreakers.com/v1/agents/$AGENT_ID/knowledge-items" \
     -H "Authorization: Bearer $LINKBREAKERS_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"kind": "AGENT_KNOWLEDGE_ITEM_KIND_WEB_PAGE", "url": "https://example.com/menu"}'
   ```

   A web page or media item comes back with `status` `AGENT_KNOWLEDGE_ITEM_STATUS_READING`, then turns `..._READY` or `..._FAILED` with a readable `failureReason` (404, a page built only by JavaScript, a site blocking bots, no text in the file, not enough room left, no credits). Read it back with `agents_get` (`GET /v1/agents/{id}`), which returns every item with its `status` and the text read in `content`. Only ready items are known by the agent. For a page that cannot be read, add its text as a Markdown item instead, or the page saved as a PDF.
3. Keep it current: `agents_knowledge_items_refresh` (`POST .../knowledge-items/{id}:refresh`) reads a page or file again (the agent keeps the previous text meanwhile); `agents_knowledge_items_update` (`PATCH`) changes a title, a Markdown item's `content`, a page's `url` or the `mediaId` (the kind cannot change); `agents_knowledge_items_delete` removes one. Replacing a media item's file re-reads it on its own, and media read as knowledge cannot be deleted (`MEDIA_IN_USE`, reference type `TYPE_AGENT_KNOWLEDGE`).
4. Create the step with `payload.chatBot`: `agentId`, `objectives` (up to 10 of `{key, label, explanation, type, required}`, `type` a `FORM_FIELD_TYPE_*`), and optionally `openingMessage`, `maxExchanges` (3 to 30), `skipWhenKnown`, `skipEnabled`, `skipLabel`. Connect `completed` (every required objective known) and `else` (skipped, message limit, out of credits); an unconnected `else` follows `completed`.

Limits: 20 knowledge items per agent and 50,000 characters of text across them (a page or file counts as the text read), titles up to 120 characters. Each visitor message the agent answers costs platform credits. Ask the user before deleting an agent or a knowledge item.

## Saving data without a form

Any step can write attributes to the visitor through `attributeCapture`:

```json
"attributeCapture": {
  "enabled": true,
  "writes": [
    {"key": "interested_in", "value": "{{choice.label}}", "type": "VISITOR_ATTRIBUTE_TYPE_STRING", "mode": "ATTRIBUTE_WRITE_MODE_SET"},
    {"key": "first_seen_at_event", "value": "{{link.metadata.event}}", "mode": "ATTRIBUTE_WRITE_MODE_SET_ONCE"}
  ]
}
```

Templates: `{{now}}`, `{{link.name}}`, `{{link.metadata.<key>}}`, and on multi-link steps `{{choice.label}}` / `{{choice.id}}`. Up to 20 writes per step.

## Recipe: the same change on many links

A change that goes on two or more links is one call, not one call per link. Name the links by id or by short link (`acme`, `linkbreak.ing/acme` or `https://linkbreak.ing/acme`); no `workflow_steps_list` first.

Route French visitors of three links to a French page, with a different page for one of them:

```bash
curl -sS -X POST https://api.linkbreakers.com/v1/workflow-steps/bulk-insert \
  -H "Authorization: Bearer $LINKBREAKERS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "links": ["link-1", "link-2", "summer-sale"],
    "eventAction": "EVENT_ACTION_COUNTRY_CONDITION",
    "payload": {"countryCondition": {"countries": [{"countryCode": "FR"}]}},
    "branches": [{"branchId": "FR", "destination": "https://acme.com/fr"}],
    "overrides": [{"link": "summer-sale", "branches": [{"branchId": "FR", "destination": "https://acme.com/fr/ete"}]}]
  }'
```

- The step goes right after each link's entry, in front of whatever the entry led to, and the canvas is laid out.
- List only the branches that go somewhere new, each with its URL: a redirect is created for it. Every branch you leave out, `else` included, keeps going where the link went before.
- A condition's branch ids: the option's id, the country code on a country condition, the language code on a language condition, `else` for everyone else.
- `overrides` holds the links that differ: its `branches` replace the shared entries with the same `branchId`, and `insertBefore` (a step id) puts the step somewhere other than right after the entry.
- `payload` is the same as for a single create; leave every `nextStepId` empty, `branches` does the wiring.

Restyle the pages of many links, with another look on one of them:

```bash
curl -sS -X POST https://api.linkbreakers.com/v1/page-themes/bulk-update \
  -H "Authorization: Bearer $LINKBREAKERS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "changes": [
      {"links": ["link-1", "link-2", "linkbreak.ing/summer-sale"], "slug": "midnight-glass"},
      {"links": ["link-2"], "theme": {"canvasColor": {"type": "THEME_COLOR_TYPE_SOLID", "colors": ["#F5F0EB"]}}}
    ]
  }'
```

Each entry in `changes` takes a template (`slug`, or `pageThemeTemplateId`), values (`theme`, as in a single page theme update) or both. A link named in a later entry gets that entry instead, as a whole: the two are not merged.

Both return one result per link, in the order named, with `succeededCount` and `failedCount`:
- Each link succeeds or fails on its own (`status` `BULK_EDIT_STATUS_SUCCEEDED` or `BULK_EDIT_STATUS_FAILED`, with `errorCode` and `errorMessage`). Retry only the failed links: calling `bulk-insert` again for a link that succeeded inserts a second step.
- `errorCode` `BULK_EDIT_NOT_STARTED` means the call ran out of time before reaching that link, which is untouched: send those links again in a new call.
- A link that succeeded under `bulk-insert` comes back with its `stepId` and the `issues` validation now finds on it.

## Pitfalls

- Never leave a branch unconnected; always finish with validate.
- Exit steps end the journey. Do not try to connect anything out of them.
- For a "Back to menu" button, prefer `backButton` on the sub-page. Connect a branch back to the menu only when the page must always lead there or the click must be recorded as a journey step.
- A media item still used by an Open media step, or as a step's own badge or cover, cannot be deleted. Point the step at other media first.
- Do not invent step ids. Use the ids returned by create/list calls.
- Do not loop over links one call at a time for the same change: use the bulk calls above.
- To push captured leads somewhere else, add a webhook (`send-leads-to-webhooks` skill).

Docs: https://linkbreakers.com/help/article/what-is-a-workflow-in-linkbreakers-and-how-it-powers-automation, https://linkbreakers.com/help/article/how-to-create-a-form, https://linkbreakers.com/help/article/edit-many-links-at-once-from-the-assistant-mcp-or-api
