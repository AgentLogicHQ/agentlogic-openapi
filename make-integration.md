# Make — Custom App Sketch

Status: prep only. No app built, no account created, no review
requested. Source: `automation-platforms-prep-dec-2.md` (Make).

## Route decision

Use the **Verified app route only**: build the app, make all
modules visible, request review from the app's Review tab with
API-docs and scenario links. An approved app is listed for every
Make user. Two known costs: the review wait (2026 reports range
from three weeks to seven months) and irreversibility — a
published app cannot be unpublished. The Community/Marketplace
route is closed to AgentLogic: it requires a signed Make
Partnership Agreement, which is an operator-only legal signature and
is not pursued.

## App shape

- **Base URL**: two products, two origins. Make custom apps have
  one base URL per app, so the practical shape is either one app
  per product (Chain Data app, Fetch + Extract app) or a first app
  for the product that proves demand. Prep recommendation: start
  with **business-shaped reads** — the platform prep names
  business verification first; within this OpenAPI pack the
  closest scenario-shaped Chain Data module is **Get Wallet
  Profile** (an address in, a trust read out).
- **Connection**: API-key connection. Make supports a connection
  whose credential is placed in a header on every request:
  - Label: `AgentLogic API Key`
  - Field: `apiKey` (secure)
  - Request header: `X-API-Key: {{connection.apiKey}}`
  - Test call: `GET /health` on the app's origin (free)
- **Modules** (one per operation, from the OpenAPI spec):
  - Module URL: the operation path (for example `/gas`,
    `/wallet-profile`, `/fetch`)
  - Method: GET
  - Parameters: exactly the operation's query parameters, with
    the same required flags
  - Response mapping: the operation's 200 JSON schema; surface
    the quota response headers as module output metadata where
    Make allows custom response headers, so a scenario can log
    `X-API-Usage-Count` and `X-API-Quota-Remaining`
  - Error handling: map 401 to a connection error ("API key
    invalid, revoked or expired"), 429 to a rate-limit error
    ("monthly quota exceeded"), 402 should never occur when the
    connection is configured, because a key is always sent
- **Test scenarios** (required before review): one working
  scenario and one error scenario per module. The error scenario
  can use a deliberately invalid address parameter to produce the
  API's 400, which proves the module surfaces API errors rather
  than swallowing them.

## What needs the operator

- A Make account under the AgentLogic ownership rule (his
  personal email; AgentLogic accounts are never brand inboxes).
- Nothing else on the Verified route.

## First concrete step

After the faster shelves (n8n, Dify) are live: build the private
custom app (connection + first module + both test scenarios) so
the only remaining actions are the operator's account signup and the
review request. Do not queue the review first — a months-long,
un-unpublishable listing should not lead the rollout.
