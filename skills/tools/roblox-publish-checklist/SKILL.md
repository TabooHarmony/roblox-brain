---
name: roblox-publish-checklist
description: "Use before publishing, updating or restarting a live Roblox game: publish vs save, places, server restarts, uploads, release gates."
when_to_use: "Also when an update isn't live, players still see the old version, a fix works in Studio but not live, images or icons are blank on live servers, a subplace can't be joined, choosing restart options, release blocked by age or rating, or asked to ship or check a build is ready."
last_reviewed: 2026-11-29
sources:
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/production/publishing/publish-games-and-places.md
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/projects/update-games.md
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/projects/version-history.md
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/projects/teleport.md
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/projects/assets/index.md
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/projects/assets/privacy.md
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/projects/assets/manager.md
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/cloud/guides/usage-place-publishing.md
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/reference/engine/classes/DataModel.yaml
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/production/promotion/content-ratings.md
  - original
---

# Roblox Publish Checklist

## When to Load

Publishing, updating or restarting a live game, and checking a build is really live. All-ages gate and fees: `roblox-growth` §2. Open Cloud from Studio with no API key: `roblox-studio-mcp` §2. Tests and live-only bugs: `roblox-debugging`.

## Owner's yes before irreversible actions

Writing the code or preparing the change is fine. Running these needs the owner's explicit yes at that moment: publishing a place, restarting or shutting down live servers, uploading assets (permanent, see below), writing or deleting live DataStore keys, creating or changing developer products and passes, anything that spends Robux, changing access or audience settings. Approval authorizes an action; it is not evidence and never turns a failed or untested gate into a pass. A platform policy (paid random items, ratings) can't be risk-accepted.

## Traps (symptom -> cause -> fix)

- **Fix committed, players still have the bug** -> a commit or a Studio **Save to Roblox** isn't live: saves create unpublished versions; only **Publish** changes what new servers load. Open Cloud place upload saves only unless `"published": true` (needs `universe:publish`; save-only needs `universe-places:write`). Restoring an old version also doesn't publish: publish it, then restart.
- **Published, some players still on the old version** -> running servers keep the version they started with; publishing moves nobody. They update only as old servers empty, or when you restart (§1). Report old and new live versions separately before crediting a fix in telemetry.
- **Can't tell which build is serving** -> stamp a build attribute (commit + UTC time) at build time and log `game.PlaceVersion`; check it in a live server before claiming a fix is live (observed: an old build served about 15 hours after the fix was committed).
- **Old build pushed back over a fix** -> a Studio window opened before the deploy still holds the old place; saving or publishing from it overwrites the newer version (observed). Close stale windows without saving.
- **Subplace: "join it from its page to test"** -> players reach non-start places by teleport. There is no setting that adds a Play button to a subplace's page; **Access Control for Places** (Audience > Access Settings) and the per-place **Direct Access Control** only decide whether deep links, invites and join-a-friend may land in a non-start place (§2). Test a subplace by teleporting from the start place, or in Studio.
- **Subplace edited, live unchanged** -> each place publishes on its own. Open it from Studio **Asset Manager > Places In Experience**, or Creator Hub **Configurations > Places > Edit in Studio**, then **Publish** that place. A live subplace server runs that place's last published version.
- **Start place overwritten by accident** -> in a place opened via Edit in Studio, **Publish** writes over that same place; **File > Publish As > Overwrite** writes over the one you pick. To swap the start place you overwrite it (save a copy first, then restart servers).
- **Icons or images blank on live servers, fine in Studio** -> local file paths and unuploaded images only resolve on your machine. Upload them (Asset Manager, Open Cloud assets API, or `open_cloud_invoke`) and set `rbxassetid://<id>`. `rbxgameasset://` works only inside the game it was imported to. An upload is permanent on the owning account or group and needs the owner's yes; assets still in moderation are invisible to players until approved.
- **Group game can't load an image or mesh** -> with Asset Privacy on, new Images, Decals and Meshes are **Restricted**: the game needs a grant, and grants to a game can't be revoked; **Open Use** can't be undone. Upload under the account or group that owns the game. Audio and video have their own sharing rules (assets privacy doc).
- **Archived an asset to tidy up, game broke** -> archive is the only removal; an archived asset stops loading everywhere, including your own games.
- **Released game, only older players can find it** -> answering **No** to the first rating question gives **Content May Vary** and releases only to age-checked users 16+. Reaching under-16 players needs the full Content Ratings questionnaire plus the all-ages gate (`roblox-growth` §2). A game without content ratings has restricted playability. Release requirements apply to every update and audience change, not only the first release. Answer truthfully: Roblox checks for mismatches and can strip ratings or moderate the account.
- **Publish fails on a big place** -> 100 MB place limit (§Limits).

## Limits

| Item | Value <!-- temporal: 2026-11 --> |
|---|---|
| Place size | 100 MB (104,857,600 bytes); larger saves/publishes may fail |
| New releases | 5 never-released games per day (re-releasing doesn't count) |
| Release account | good standing, at least 2 days old, age check |
| Restart delay ("bleed-off") | 1-60 min in the docs; the live panel may offer a different range |
| `BindToClose` | server waits up to 30 s for bound functions, then shuts down |

## 1. Restarting servers (official)

Creator Hub: **Configurations > Server management**, select places, **Restart Servers**.

- **Restart only servers with outdated versions**: tick it unless your update ignores place version; otherwise you disconnect up-to-date servers too.
- **Delay server restart**: time for players to finish and leave on their own before the restart moves them, not a save window. During it, Play matchmaking skips these servers, but invites, teleports and join-a-friend still land in them.
- After the delay Roblox teleports everyone to the new version; all players from one old server go to the same new server.
- **Custom payload** (Creator Hub) / `attributes`: optional JSON delivered with `DataModel.ServerRestartScheduled(restartTime, source, attributes)` on affected servers (`source = Enum.CloseReason.DeveloperUpdate`; Roblox maintenance fires it with `RobloxMaintenance` and empty attributes). It does nothing unless a server script listens; use it for a countdown, save prompt or early teleport.
- Restarting doesn't stop new joins; to close the game, revoke public access.
- Without a restart, versions mix until old servers empty: restart when the save format or remotes changed.
- Lobby plus match games (reported by one team): restart only the lobby place with a delay and leave match servers so rounds finish; name the place in every Open Cloud restart request, since one that names none restarts everything (reported).

## 2. Place access settings (official)

| Setting | Effect on non-start places |
|---|---|
| Fully open | any teleport from any game, deep links, invites, join-a-friend |
| Limited to same universe | only teleports from within your game (client or server) |
| Secure within universe only | only server-initiated `TeleportAsync` from within your game |
| Direct Access Control (per place) | overrides the game-level setting for that non-start place |

When it isn't Fully open, a friend joining someone in a subplace lands in the start place. Client `TeleportService:Teleport()` is deprecated.

## 3. Release gates (block on any failure)

| Change touches | Check before publishing | Skill |
|---|---|---|
| Saves or schema | old data loads, migration retry-safe, shutdown saves in 30 s | `roblox-data` |
| Images, meshes, sounds | every id is `rbxassetid`, owned by the game's owner, moderated | above |
| Places | each changed place published; build stamp read in a live server | above |
| Ratings or audience | questionnaire matches new content | above |

Each pass cites evidence (test, log, live readback, screenshot). Output READY, NOT READY or READY WITH ACCEPTED RISK (named risk, owner, rollback), blockers first.

## 4. Tools

The built-in Studio MCP saves with `save_place` (never publishes) and changes places, settings, products and passes through `open_cloud_invoke` with no API key, under per-game permissions (`roblox-studio-mcp` §2). Each of those writes still needs the owner's yes.
