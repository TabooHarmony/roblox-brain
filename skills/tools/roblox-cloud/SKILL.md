---
name: roblox-cloud
description: "Use for Roblox Open Cloud: API keys, OAuth 2.0, webhooks, scopes, token lifecycle, DataStore or messaging access from outside the game."
when_to_use: "Also for scripts that read stats or saves externally, publishing places by API, HttpService calls, and auditing API key permissions."
last_reviewed: 2026-11-27
sources:
  - https://create.roblox.com/docs/projects/teleport
  - https://create.roblox.com/docs/projects/teleport-private-servers
  - https://create.roblox.com/docs/cloud/guides
  - https://create.roblox.com/docs/cloud/auth/api-keys
  - https://create.roblox.com/docs/cloud/auth/oauth2-overview
  - https://create.roblox.com/docs/cloud/auth/oauth2-develop
  - https://create.roblox.com/docs/cloud/webhooks/webhook-notifications
  - https://create.roblox.com/docs/cloud/guides/analytics
  - https://devforum.roblox.com/t/test-ads-manager-api-now-on-open-cloud/4766543
---

# Roblox Open Cloud

## When to Load

Open Cloud, OAuth, webhooks, HttpService, teleport handoffs. In-game data: `roblox-data`, `roblox-server-data`.

## Quick Reference

### Choose authentication first

- **API key:** server, CI, bot, webhook worker, or owner automation. Scope to required resources and operations.
- **OAuth 2.0:** third-party app needs user-granted access to Roblox resources; authorization code flow with PKCE.
- Never expose credentials or tokens in replicated or browser code.

### REST mechanics

- Resources generally use `https://apis.roblox.com/cloud/v2/...`; confirm each endpoint and legacy v1 exceptions.
- Read `nextPageToken`; send it back as `pageToken` unchanged.
- Use `updateMask` only for fields intended to change.
- Poll returned Operations with bounded backoff.
- Treat 429 and `RESOURCE_EXHAUSTED` as quota signals; honor `Retry-After`.

### OAuth essentials

1. Register exact redirect URLs and minimum scopes.
2. Fresh high-entropy `state` + PKCE verifier/challenge per attempt.
3. Verify `state` before exchanging the single-use code.
4. Exchange/refresh through a trusted backend; replace rotated refresh tokens atomically.
5. `userinfo` identity, `introspect` activity, `token/resources` granted access.
6. Reauthorize on scope change; revoke on disconnect.

Public clients require PKCE; confidential clients keep secrets server-side and also use PKCE.

### Webhooks and HttpService

- Verify signatures, reject stale deliveries, deduplicate IDs, return 2XX quickly, and process asynchronously.
- In-experience: confirm HttpService support. Use HTTPS and a Roblox Secret for `x-api-key`.

### Stats and refunds by API

Analytics Query (incl. `SponsoredAds*`), Alerts, Experiments, refund webhooks: full.md §8.8–8.10.

### Failure boundaries

Validate paths, schemas, scopes, permissions and grants separately; retry only transient failures.

> Auth and handoff workflows: [references/full.md](references/full.md)

**Agent in Studio?** The built-in Studio MCP's `open_cloud_invoke` calls Open Cloud with no API key, on scopes the user grants per game: prefer it for uploads, products, passes, settings. Keys stay for CI, servers and non-grantable scopes (`roblox-studio-mcp` §2).
