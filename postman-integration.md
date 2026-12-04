# Postman — Import Sketch

Status: prep only. No workspace or collection published.

Postman imports OpenAPI directly, which makes this pack the
fastest shelf to stand up once a Postman account exists (the
account itself is an operator signup step, batched on his list).

1. Import `agentlogic-key-auth.openapi.yaml` as a new API /
   collection. Postman reads the two `servers` and the per-
   operation server overrides, so Chain Data and Fetch + Extract
   requests land on their correct origins.
2. The `ApiKeyAuth` security scheme imports as collection auth:
   header `X-API-Key`, value `{{agentlogic_api_key}}`. Set the
   variable at environment level only — never save a real key
   into the collection or a public workspace.
3. Create two environments:
   - **Verify**: a restricted, clearly labelled verify key with a
     small monthly quota, used only for collection runs and the
     monitor below.
   - **Buyer template**: no key value at all; this is the shape a
     buyer copies, filling in the key issued for their channel.
4. Collection runner order that proves the pack end to end:
   `GET /health` (either origin) → `GET /gas?chain=base` →
   `GET /block?chain=base` → `GET /fetch?url=https://example.com`
   → `GET /extract?url=https://example.com`. Assert 200s and the
   presence of `X-API-Key-Id`, `X-API-Usage-Count` and
   `X-API-Quota-Remaining` on the paid calls.
5. A Postman Monitor on the Verify environment (hourly is plenty)
   doubles as an uptime and quota-header check; failures surface
   as monitor alerts rather than buyer reports.

Publishing a public workspace or an API Network listing is a
separate, later decision — nothing in this prep submits or
publishes anything.
