# AgentLogic Key-Authenticated OpenAPI Pack

`agentlogic-key-auth.openapi.yaml` is one OpenAPI 3.1 document for
every AgentLogic route an automation platform can call with an API
key:

- **Chain Data API**: 28 paid reads (balances, tokens, blocks,
  transactions, ENS, gas, wallet profile, Bitcoin, Lightning,
  Solana, logs, contract reads, cost basis, and more)
- **Fetch + Extract API**: 2 paid reads (`/fetch`, `/extract`)
- **`/health`**: free, exposed by both origins

It was generated from the two products' live OpenAPI documents and
converted from the x402 payment form to the key-authenticated form:

- Security scheme `ApiKeyAuth`: API key in the `X-API-Key` header
  (format `al1_<keyId>_<secret>`). An `Authorization: Bearer al1_...`
  header is also accepted, but platforms should configure
  `X-API-Key`.
- Every paid operation carries its published price in its
  description and in `x-agentlogic-price-usd`. Key-authenticated
  calls are metered against the key's monthly quota (UTC calendar
  month); they do **not** settle USDC per call. The price is the
  route's x402 list price and the value basis for key plans.
- Successful key-authenticated responses document the quota
  headers the API actually returns: `X-API-Key-Id`,
  `X-API-Usage-Period`, `X-API-Usage-Count`, and — when the key
  has a finite quota — `X-API-Quota` and `X-API-Quota-Remaining`.
- Errors: no key at all falls back to the x402 flow (`402`);
  an invalid, revoked or expired key returns `401`; an over-quota
  key returns `429` and the refused call is not counted.

Each operation declares its own `servers` entry, because the two
products live on different origins:

- `https://chain-data-api.agentlogic.workers.dev`
- `https://fetch-extract-api.agentlogic.workers.dev`

## Platform notes

- `make-integration.md` — Make custom app sketch (Verified route)
- `zapier-integration.md` — Zapier integration sketch and its gates
- `postman-integration.md` — importing the spec into Postman

## Keys

Keys are issued manually per channel (AgentLogic's standing rule).
A key sold for one channel is labelled for that channel, carries
that plan's monthly quota, and can be revoked independently. Never
embed a key in a public template, scenario, Zap or collection;
store it only in the platform's credential/connection vault.
