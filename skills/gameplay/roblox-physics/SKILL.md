---
name: roblox-physics
description: "Use when fixing or reviewing Roblox physics: ragdolls, corpses, knockback, network ownership, raycasts that miss, debris and contact cost."
when_to_use: "Also when parts fling, jitter, sink through the floor or desync, ragdolls twitch or won't go limp, shots pass through parts, placement rays miss, debris lags, impulses vanish, or bot deaths launch wrong."
last_reviewed: 2026-11-28
sources:
  - original
  - https://create.roblox.com/docs/reference/engine/classes/AnimationConstraint
  - https://create.roblox.com/docs/reference/engine/classes/BasePart
  - https://create.roblox.com/docs/reference/engine/datatypes/RaycastParams
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/reference/engine/classes/Humanoid.yaml
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/reference/engine/classes/WorldRoot.yaml
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/reference/engine/classes/GeometryService.yaml
---

# Roblox Physics

## When to Load

Fixing or reviewing ragdolls, corpses, knockback, ownership, hit queries or physics cost. Server Authority: `roblox-security`.

## Quick Reference

### Traps
- New R15 rigs (2026) have **no `Motor6D`**: 15 `AnimationConstraint` + 14 enabled `BallSocketConstraint`. Don't add sockets on top (it shakes). Never write `C0`/`C1`.
- Limp needs `IsKinematic = false` **and** `AngularStrength = 0` (or `Enabled = false`); `IsKinematic = false` alone stays stiff (Studio 2026-11).
- Pelvis twitches while limp: the animated **Root** joint (HRP→LowerTorso) still drives it. Weld HRP-LowerTorso during ragdoll; restore Root on get-up.
- R15 limbs default `CanCollide = false`; a live Humanoid keeps forcing it. Corpse: limbs `CanCollide = true`, destroy Humanoid and HRP.
- Knockback on the death frame is mostly lost. Apply it one physics step later, once, on `AssemblyRootPart`.
- `CanQuery = false` hides a part from rays and overlaps, but only when `CanCollide = false` (docs). Colliding helpers still block rays.
- Rays hit `CanCollide = false` parts by default; `RespectCanCollide = true` uses CanCollide instead.
- Clients can't push server-owned parts. At 120 ms ping hitter-owned reacts in ~67 ms vs ~200 ms; mid-flight handoff is a small pop.
- Bots are server-owned, players client-owned: launches differ.
- Debris cost is contacts: free parts hold far more contacts than they touch. Motor6D/bones don't help.
- `FragmentAsync` failed on the stock head mesh; 240 fragments froze ~221 ms, ~60 was fine (field-measured).

### Limits
- 5.5k physics parts: 60-70 ms/step; 5k anchored via `BulkMoveTo`: 6-11 ms.
- Resting 1,750-part assembly: ~11 ms/step until anchored.

### Review checklist
- Ragdoll stiff/shaky -> strength 0? extra sockets? Root welded?
- Limbs sink -> limb CanCollide, Humanoid gone?
- Launch weak/random -> death-frame push, owner, once on root?
- Shots pass through -> CanQuery+CanCollide, filters, group.
- Placement refused -> Include has colliders, RespectCanCollide, client told why?
- Physics ms high -> `Stats.ContactsCount` delta; anchor at rest.

> Evidence and snippets: [references/full.md](references/full.md)
