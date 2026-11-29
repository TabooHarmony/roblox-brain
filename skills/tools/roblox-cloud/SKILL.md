---
name: roblox-cloud
description: "Use when building, fixing or auditing Roblox Open Cloud calls outside Studio: API keys, OAuth 2.0, webhooks, HttpService, secrets, place publishing."
when_to_use: "Also when an API key stops working, 401/403 or 'scope not authorized', 429 rate limits, OAuth refresh fails, webhook signature mismatch or deliveries stop, GetSecret errors, publishing by API, refund webhooks, or reviewing key permissions."
last_reviewed: 2026-11-29
sources:
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/cloud/auth/api-keys.md
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/cloud/auth/oauth2-reference.md
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/cloud/auth/oauth2-registration.md
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/cloud/auth/oauth2-overview.md
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/cloud/webhooks/webhook-notifications.md
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/cloud/reference/rate-limits.md
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/cloud/reference/patterns.md
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/cloud-services/http-service.md
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/cloud-services/secrets.md
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/cloud/guides/usage-place-publishing.md
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/production/publishing/badges.md
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/reference/engine/classes/BadgeService.yaml
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/cloud/guides/analytics/index.md
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/cloud/guides/alerts/index.md
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/cloud/guides/error-reporting/index.md
  - original
---

# Roblox Open Cloud

## When to Load

Open Cloud from a backend, CI, bot, webhook receiver or `HttpService`. An agent in Studio calls Open Cloud with no key through `open_cloud_invoke` (`roblox-studio-mcp` §2); keys are for CI, servers and scopes the MCP can't grant (badges, data store control, alerts). Data store semantics: `roblox-data`; CI publish key: `roblox-tooling`; server restarts: `roblox-publish-checklist`.

"Observed" = seen in the owner's projects; re-test on yours.

## Traps (symptom -> cause -> fix)

- **Key worked for weeks, now 401** -> a key not used or updated for **60 days auto-expires**, even with no expiry date. Toggle Enable Key off/on or edit any property. `Revoked` (group key whose creator lost group permission) and `Moderated` need Regenerate Key.
- **Key fails only from game servers** -> IP restriction. Roblox says don't IP-restrict a key used from places.
- **One leaked key exposes everything** -> a key acts with its owner's permissions; with **Restrict by Experience** off it reaches all the owner's games, future ones included. Group automation: a dedicated alt account with a minimal group role owns the key.
- **403 / "Scope not authorized" with a broad key** -> each operation has its own scope (read it from the OpenAPI spec); check creator permission, key scope and resource separately. `POST api-keys/v1/introspect` shows what the key holds.
- **429 across unrelated scripts** -> API key limits are **per owner (user or group) across all its keys**, wherever calls come from; OAuth limits are per access token. Read `x-ratelimit-remaining`/`-reset`, honor `retry-after`; undocumented limits exist.
- **Next page returns 400** -> any filter changed between pages; only `pageToken` may change.
- **OAuth refresh fails after it worked** -> refresh tokens are **single-use** (90-day life): every refresh returns a new one. Store it atomically before use, one refresher per user; a racing refresh can store a spent token.
- **OAuth works for the team, nobody else can sign in** -> an unreviewed app is in **private mode, 10 unique users**. Publishing needs an ID-verified owner, a 1-minute demo video and scopes within one app category.
- **Webhook deliveries stopped for good** -> after 5 failed attempts Roblox stops and treats the URL as invalid: fix the endpoint, then update the webhook config. Answer 2XX within **5 s**, queue the work, dedupe by notification id (at-least-once).
- **Webhook signature never matches** -> `roblox-signature: t=<ts>,v1=<sig>`; `v1` = Base64(HMAC-SHA256(secret, `"<t>.<raw body>"`)). Hash the raw bytes, not re-serialized JSON; reject stale `t`. No secret configured = only `t=`.
- **`HttpService` call to Open Cloud rejected** -> only a listed subset of endpoints works in game; only `x-api-key` and `content-type` headers; `x-api-key` must be a `Secret`; `..` is banned in path parameters (data store keys containing `..` are unreachable from a game). Port 1194 and ports below 1024 except 80/443 are blocked.
- **`HttpService:GetSecret` raises `Can't find secret with given key`** -> secrets exist only on live servers and collaborative tests, never in local Play or client scripts. Add Local Secrets (Experience Settings > Security) for Studio; needs Allow HTTP Requests.
- **Rotated secret ignored** -> running servers kept the old value until restarted (observed). Rotate, then restart.
- **Key shipped in the place file** -> a gitignored local credential module still builds into the place when Rojo maps its folder (observed). Use Local Secrets; publish from CI.
- **API publish "succeeded", players see the old game** -> publishing never restarts running servers (`roblox-publish-checklist`), and a request without `"published": true` only saves a version (§1).
- **Refunded developer product kept its benefit** -> Roblox revokes passes and avatar items itself; developer product benefits are yours to reverse, idempotent on the transaction id (§2).

## Limits

| Item | Value |
|---|---|
| OAuth code / access token / refresh token | 1 min single-use / 15 min (`expires_in: 899`) / 90 days single-use |
| OAuth redirect URLs | HTTPS, `http(s)://localhost`, custom schemes; max 10, 256 chars each; users 13+ |
| API key idle auto-expiry | 60 days |
| `HttpService` from one game server | 500 req/min general; Open Cloud **2,500/min, counted separately**; over it calls stall ~30 s |
| Secrets per game | 500; owner only; domain `*` (avoid), `*.example.com` or exact host |
| Webhook | 2XX within 5 s; 5 attempts then disabled |
| Badge creation | 5 free per game per 24 h (GMT), then **100 Robux each**: automation must refuse to pay |
| `AwardBadgeAsync` | 50 + 35 × players per minute; in Studio only **disabled** badges award (enabled returns `true`, awards nothing) |
| Analytics Alerts / Error Reporting | 20 alerts per experience (`409 MAX_ALERT_REACHED`) / 60 req/min per key, 100 creator rules |

## 1. Place publishing by API

<!-- temporal: 2026-11 -->
Current docs (2026-11) publish through the Assets API: `PATCH https://apis.roblox.com/assets/v1/assets/{placeId}`, multipart `request={"assetId":…,"assetType":"Place","published":true}` + `fileContent` (`.rbxl` as `application/octet-stream`, `.rbxlx` as `application/xml`). Omitting `published: true` saves an unpublished version. Scope `universe:publish`; save-only needs `universe-places:write`. It returns an operation: poll `GET assets/v1/operations/{id}` until `done`, then read `response.revisionId` or `error`. The legacy `universes-api` `v1/{universeId}/places/{placeId}/versions?versionType=Published` still exists in the spec.

It doesn't update `EditableImage`, `EditableMesh`, `PartOperation`, `SurfaceAppearance` or `BaseWrap`: publish those from Studio. Restart is a separate call (`:restartServers`, `universe:write`).

## 2. Webhook triggers that need code

- **Transaction Refunded**: developer products, passes, private servers, paid access; **not subscriptions** (separate **Subscription Refunded**). Reverse developer product grants (`roblox-monetization`).
- **Right to Erasure Request**: delete the user's data, including data outside the data store templates (`roblox-data`).
- **Early Harm Detection**: an experiment shows critical harm in its first 24 h (`roblox-growth`).

## 3. Observed cross-universe gotchas

- Meshes and models uploaded by one owner may not load in another private universe until it is granted use (Asset Permissions API, `asset-permissions-api/v1/assets/permissions`); grants are permanent. Uploading under the group that owns the universes avoids most grants.
- Open Cloud `publishMessage` reaches live servers, not Studio playtests: test on a private live server.
- Legacy cookie-auth endpoints can break without notice; legacy endpoints that accept API keys or OAuth carry Open Cloud's beta guarantee.
