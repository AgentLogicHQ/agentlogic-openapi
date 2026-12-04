# Zapier — Integration Sketch

Status: prep only. No integration built, no account created, no
submission. Source: `automation-platforms-prep-dec-2.md` (Zapier).

## What public listing actually requires

- The API owner's own company submits (a contractor may build).
- An admin account on a **company-domain email**.
- A **non-expiring test account** for Zapier's reviewers.
- Every visible action proven in a live Zap with a successful run.
- **At least 3 users with live Zaps before submission.**
- After approval the integration carries a Beta tag for 90 days.
  Review first contact is typically within a week; 2026 reports
  put approval at 14–35 days. Publishing is free; there is no
  Zapier-side billing or revenue share — settlement is entirely
  against AgentLogic API keys. Bonus surface: approved public
  integrations also appear on Zapier MCP.

## Integration shape (Platform UI or CLI)

- **Authentication**: API key auth (Zapier accepts it; OAuth v2 is
  the smoother review path, but AgentLogic's auth *is* a key, so
  the honest shape is API-key auth):
  - Connection field: `api_key`, label "AgentLogic API Key"
  - Auth data placed in headers: `X-API-Key: {{bundle.authData.api_key}}`
  - Test request: `GET https://chain-data-api.agentlogic.workers.dev/health`
    (free; proves reachability — note the health route ignores
    the key, so the reviewer test account below is what proves
    key validity on a paid action)
- **Scope one integration first.** The platform prep scopes
  business verification first (name in, verdict out); within this
  OpenAPI pack, start with a small Chain Data action set:
  - Action: **Get Gas Prices** (`GET /gas`, chain select)
  - Action: **Get Latest Block** (`GET /block`, chain select)
  - Action: **Get Wallet Profile** (`GET /wallet-profile`,
    address + optional chain)
  - Add Fetch + Extract actions (`/fetch`, `/extract`) in the
    same integration only after the first actions have live
    users; a second Zapier integration is not needed, because
    actions may call either origin.
- **Input fields**: mirror the OpenAPI parameters one-for-one
  (required flags identical). Chain is a dropdown with the five
  values `base, ethereum, polygon, arbitrum, optimism`, default
  `base`.
- **Output fields**: mirror the 200 response schema; also expose
  the quota headers as output fields where Zapier permits
  response-header capture, so users can see their monthly usage.
- **Zap templates** (needed for the 3-live-users gate): publish
  template Zaps for the first actions (for example: new row in a
  sheet → Get Wallet Profile → post the trust read to Slack).

## What needs the operator

- The Zapier developer account signup under the ownership rule,
  with the company-domain admin email (which domain email to use
  is the operator's call, batched with the signup).
- Approval to create the **non-expiring reviewer test account**:
  a standing AgentLogic API key with a modest quota, labelled for
  Zapier review. It is a durable credential, so it is designed
  and recorded before it is minted — it is not created by this
  prep.
- Recruiting the 3 users with live Zaps is a demand-proof task
  from AgentLogic's own early users, not a formality.

## First concrete step

Downstream of a key-gated listing with subscribers (the prep
sequences Zapier after RapidAPI): if that listing shows any
subscribers, scope this single integration in the same pass —
action set, Zap templates, reviewer test-account design — and
batch the account signup for the operator. Until the key-gated route has
users, there is nothing submittable here.
