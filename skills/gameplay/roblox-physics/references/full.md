# Roblox Physics: Full Reference

Only what models get wrong. "Field-measured" means measured in the owner's projects (one project each; verify on your content). Code is illustrative.

## 1. Character rigs: AnimationConstraint (2026-11)

With `StarterPlayer.AvatarJointUpgrade` on (default for new experiences; a Studio setting, not script-writable), R15 characters spawn with `AnimationConstraint` joints. A default R15 checked in Studio in November 2026 had **no `Motor6D`**: 15 `AnimationConstraint`s, 14 enabled `BallSocketConstraint`s, 4 `RigidConstraint`s. Code that searches for `Motor6D` silently finds nothing. <!-- temporal: 2026-11 -->

| Motor6D habit | On an AnimationConstraint rig |
|---|---|
| `FindFirstChildOfClass("Motor6D")`, `IsA("Motor6D")` | Returns nothing / `false`. Accept `AnimationConstraint`, fall back to `Motor6D` for legacy and custom rigs |
| Write `C0`/`C1`/`Part0`/`Part1` | Read-only aliases of the attachments. Don't write them, and don't edit `RigAttachment.CFrame` (breaks retargeting) |
| `neck.C0 = base * rot` per frame | `joint.Transform = rot * joint.Transform` in `RunService.PreSimulation` (the `Animator` overwrites `Transform` before that); skip frames where `Animator.EvaluationThrottled` |
| Server writes C0 to replicate a pose | Evaluate on clients; sync inputs via attributes or `UnreliableRemoteEvent` |

`IsKinematic = false` makes a joint chase `Transform` with force: `LinearStrength`/`AngularStrength` are normalized frequency (`f / 60`; `0` = no force; well above `1` goes unstable), `*Damping` `1` = critical.

## 2. Ragdolls

### 2.1 Limp settings (Studio-measured 2026-11)
One run, default R15, server-owned, Humanoid in `Physics`, `BreakJointsOnDeath = false`, dropped tilted 80° with limb impulses; mean joint deviation after 4 s:

| AnimationConstraint setting | Deviation | Result |
|---|---|---|
| `IsKinematic = true` (default) | 0.0° | Rigid |
| `IsKinematic = false`, defaults (`AngularStrength = 1`, `LinearStrength = 1`, `MaxTorque = 3000`) | 2.1° | Powered, holds pose |
| `IsKinematic = false`, `AngularStrength = 0` | 44.5° | Limp |
| `Enabled = false` (built-in sockets only) | 44.3° | Limp |

Rules:
- **Don't add a `BallSocketConstraint` per joint on top of the built-in ones.** Measured: hand-built sockets doubled a rig's 14 sockets to 28 and it shook. List the rig's constraints by class first.
- `Humanoid.BreakJointsOnDeath` defaults to `true`: set it `false` for death ragdolls, or there is nothing left to simulate.
- `Humanoid:ChangeState` works only on the side that owns the character.
- Recover by restoring the recorded values (don't rebuild joints), then `GettingUp`, then return ownership.
- For a temporary ragdoll, don't destroy the Humanoid (it removes the controller; [DevForum 2026-09](https://devforum.roblox.com/t/ragdoll-freezes-character-in-its-last-animator-frame-position-without-actually-ragdolling/4876539/2)). Destroying it is right only for finished corpses (§2.3).

### 2.2 Pelvis twitch: swap the Root joint (field-measured)
Intermittent pelvis spasms while limp come from the **animated Root joint (HumanoidRootPart→LowerTorso)** still pulling LowerTorso toward its animated pose, not from the waist joint or torso collisions. Do not "keep Root" during ragdoll: disable it and hold HumanoidRootPart to LowerTorso with a fixed connection for the ragdoll's duration; on get-up destroy the weld and re-enable Root.

```luau
-- Illustrative. root = the joint linking HumanoidRootPart and LowerTorso
-- (AnimationConstraint or Motor6D).
local function lockRoot(character: Model, root: any): WeldConstraint
	local weld = Instance.new("WeldConstraint")
	weld.Part0 = character:FindFirstChild("HumanoidRootPart") :: BasePart
	weld.Part1 = character:FindFirstChild("LowerTorso") :: BasePart
	weld.Parent = weld.Part0
	root.Enabled = false
	return weld -- on get-up: weld:Destroy(); root.Enabled = true
end
```

### 2.3 Corpses
- **R15 limbs ship with `CanCollide = false`, and a live Humanoid keeps forcing them non-colliding.** For a physics corpse: set every limb `CanCollide = true`, then destroy the Humanoid and the HumanoidRootPart once the joints are limp. Otherwise limbs sink and fall out of the world while the torso lands. Keep any root collision box no wider than the body.
- Settle: anchor once every part moved under ~0.25 studs and 5° for 0.3 s, never in the air; wake on a hit; cap the count and fade oldest first.
- Client-simulated death copies must drop rig attachments or their Humanoid rebuilds joints.
- `GeometryService:FragmentAsync` (Voronoi split into MeshParts) worked on R15 torso and limbs but **failed on the default head mesh**: use a custom head mesh or pre-made pieces. Cap simultaneous fragments: ~60 was fine; 240 in one spot froze ~221 ms (field-measured).

### 2.4 Knockback on kill (field-measured)
A push applied on the death frame, before the joints come apart, is mostly lost (bodies moved ~3 studs while survivors flew). Apply it **one physics step later** (after the next `PostSimulation`/`Heartbeat`), once, to `AssemblyRootPart`.

### 2.5 Bot vs player death launch
Player characters are client-owned, server R15 bots are server-owned. When bots fly off randomly, check in order: owner (set it deliberately), that the impulse is applied **exactly once** to the assembly root and scaled by `AssemblyMass`, and Humanoid state (Dead/Physics, `BreakJointsOnDeath`) at the moment of the push. A disabled `Dead` state prevents `Humanoid.Died`; keep bot-only corpse workarounds off real players.

### 2.6 Overlapping effects
One recovery owner for stacked stun/ragdoll effects; a second effect must not snapshot modified joints as "original".

## 3. Network ownership and authority

- **A client cannot push a server-owned part.** For responsive hits on shared bodies give ownership to the hitter: at ~120 ms ping a client-owned body reacts in ~67 ms vs ~200 ms through the server (full round trip). Handing ownership off mid-flight causes only a small pop. Use hysteresis: last hitter for a few seconds, else nearest player within a radius; damage stays on the server.
- Impulses that "only work the first time" are usually ownership: apply on the owner ([DevForum 2026-09](https://devforum.roblox.com/t/applyimpulse-and-applyangularimpulse-only-working-properly-the-first-time-they-are-called-on-a-basepart/4887247/17)). Velocity survives anchor/unanchor: reset `AssemblyLinearVelocity`/`AssemblyAngularVelocity` on re-release.
- A client can't make a server-anchored part fall by unanchoring it locally. For client debris, clone into a local folder and hide the original locally.
- Moving an anchored HumanoidRootPart on the client doesn't replicate, so server position checks silently reject actions.
- Anchoring a character root to freeze it gives infinite assembly mass: mass-scaled forces become infinite and position goes NaN on unanchor. Freeze with zero walk/jump instead.
- Client simulation only runs in streamed-in areas: parts ~1,400 studs from the character didn't simulate.
- Classic: player-owned physics is not a security boundary. Server Authority (`Workspace.AuthorityMode = Server`) keeps core objects server-owned with prediction; `SetNetworkOwner()` is not a substitute. Continuous input goes through `RunService:BindToSimulation()` (needs `Workspace.UseFixedSimulation`); make hit transitions idempotent across resimulation. Movers and legacy `BodyMover`s may need rework ([DevForum 2026-07](https://devforum.roblox.com/t/full-release-ship-fair-and-competitive-games-with-server-authority/4727993/5)). Details: `roblox-security`.

## 4. Velocity, impulses, assemblies (field-measured)

- Set velocity and impulses on `part.AssemblyRootPart`. On a massless welded part it didn't move the body and desynced client and server.
- Judge a launch by `AssemblyCenterOfMass`/`AssemblyLinearVelocity`, not one part (a tipping plate raised a corner 88 studs at zero velocity).
- Rebuilding welded collision parts right after an impulse drops the impulse (speed read 0 over 10 hits). Apply impulses after any rebuild.
- Setting `CFrame` on a part welded into a moving assembly moves the whole assembly: disable the weld, resize/move, re-enable.
- Overlapping client copies launched up to 330 studs/s despite `NoCollisionConstraint`s; cap rise, speed and spin in `Heartbeat`.
- `LinearVelocity` overrides Humanoid air control; disabling it lets the Humanoid zero sideways speed at once. Keep it on and aim it at current velocity minus `Gravity * dt` on Y to keep dash momentum.
- `IKControl` on arms flipped 120-180° per frame when a hand crossed the chest or went overhead. Use analytic two-bone IK into `Transform` in `PreSimulation`, elbow bent toward a fixed pole.

## 5. Raycasts and spatial queries

### 5.1 CanQuery, CanCollide, RespectCanCollide
- `BasePart.CanQuery = false`: raycasts and spatial queries never include the part, **but the docs say `CanCollide` must be `false` for `CanQuery` to take effect.** So: shots passing through non-colliding debris -> `CanQuery = false` on it; set it `true` (or overlap-query those pieces) for debris that should react.
- A colliding helper with `CanQuery = false` still blocks rays: invisible colliding boxes caught every close melee ray.
- Raycasts hit `CanCollide = false` parts by default. `RaycastParams.RespectCanCollide = true` uses each part's `CanCollide` instead of `CanQuery`. Floors built as a visual MeshPart (CanCollide off) over an invisible collider need this decided deliberately.
- Also check `RaycastParams.CollisionGroup` and filter lists before blaming the part.

### 5.2 Filters
- `ExcludeInstances`/`IncludeInstances` (modern) combine; exclusion wins. `IncludeInstances = nil` = everything, `{}` = nothing. Legacy `FilterDescendantsInstances` + `FilterType` still works.
- An Include filter only hits descendants of the listed instances: invisible collider parts outside the arena folder make placement rays miss real floors.
- Server-validated actions (placement, use) must send the player a visible refusal reason; a server-only warning looks like "the tool does nothing".
- Blasts need an explicit radius or overlap query (`GetPartBoundsInRadius`) with distance falloff to affect debris.
- Rays stop at the first hit. To damage and pass through (foliage), damage the hit, add it to `ExcludeInstances`, recast from the hit point.

### 5.3 New cast options (2026-11)
- `RaycastParams.Margin` (>= 0) expands the cast shape; non-zero on `Raycast` makes it a sphere cast. The expanded shape counts toward the size limit.
- `RaycastParams.SizeGradient` (>= -1) scales the shape over the cast (`1` ends twice as large); for cone melee sweeps.
- `WorldRoot:Shapecast(part, dir, params?, cframeOverride?, sizeOverride?)` casts a part's geometry from another pose without moving it; ignores parts initially intersecting (use `GetPartsInPart`), max 1024 studs, throws on Terrain. <!-- temporal: 2026-11 -->
- Fast bodies can skip a short contact window on a slow frame: test the segment from previous to current position.

## 6. Contacts and debris cost

### 6.1 Measured (field-measured)
| Case | Cost |
|---|---|
| Free part in a dense map of small parts | ~300 contacts while touching ~2 |
| ~100 free debris pieces | 30k contacts, 30-45 ms physics |
| Collision group: debris ignores tiny map parts | 239 -> 41 contacts per piece |
| 1,750-part fallen piece at rest, unanchored vs anchored | 17 ms vs 6 ms per step |
| 5.5k physics parts vs 5k anchored via `BulkMoveTo` | 60-70 ms vs 6-11 ms |
| Waking a large settled body for an unrelated hit | ~41 ms physics for seconds |

### 6.2 Rules
- The cost is collision contacts, not which machine simulates. Driving debris with `Motor6D`s or bones doesn't remove it: bones need pre-made skinned meshes and Motor6Ds add rig overhead. Cheap debris = anchored, non-colliding parts moved by your own sim with one `workspace:BulkMoveTo` per frame, raycasts for landing; or one invisible physics proxy per chunk carrying anchored visuals.
- `Stats.ContactsCount` is scene-wide: price an object by reading it before and after adding it. `GetTouchingParts` won't show the hidden contacts.
- Anchor big resting debris after ~1 s still; client piles: anchor below ~0.5 studs/s and 0.3 rad/s held 0.5 s. Settle loot only when slow (~0.15 s) and grounded (lowest point within ~0.25 studs of a down-ray hit); anchoring on the first slow frame caught 9 of 22 pieces mid-bounce.
- Wake settled bodies only for events that can remove their support.
- Separate client simulations diverge: replicating a collapse event doesn't make rubble settle identically. Replicate transforms or simulate on the server if it must match.

### 6.3 Contact data: `BasePart:BindToCollisionSummaries` (2026-10)
Per-frame callback after simulation with `Point`, `Normal`, `RelativeVelocity`, `Area`, `Part1` per contact patch. Cost scales with subscribed parts; no summaries for sleeping-on-sleeping or `CanCollide = false`. **Nothing replicates**: each peer sees only collisions it owns, so a client-owned body reports on its owner (server velocity was too coarse: a 19 studs/s throw read ~5). Impact speed = `math.abs(s.RelativeVelocity:Dot(s.Normal))`. Validate damage on the server. <!-- temporal: 2026-11 -->

### 6.4 Mesh collision: `Tunable` (2026-10)
`Enum.CollisionFidelity.Tunable` exposes `CollisionPrecision` (0-1, set in Studio, not by game scripts; engine picks the default from mesh size). Cheaper options: `Box`, `Hull`. <!-- temporal: 2026-11 -->

## 7. Collision changes (DevForum 2026)

A 2026 collision change broke obby techniques and a November wedge fix also changed block collisions ([thread](https://devforum.roblox.com/t/wedge-collision-fix-alters-block-parts-and-other-non-wedge-collisions-breaking-high-level-obbies/4997906/1)). Don't build on unintended physics; re-test collision shapes after engine updates.

## 8. Review checklist

| Symptom | Check | Fix |
|---|---|---|
| Ragdoll stays stiff | `AngularStrength` still 1 | `AngularStrength = 0` or `Enabled = false` (§2.1) |
| Ragdoll shakes | Extra sockets on a rig with built-in ones | Remove added sockets (§2.1) |
| Pelvis twitches while limp | Root joint still enabled | Weld HRP-LowerTorso, restore on get-up (§2.2) |
| Corpse limbs sink | Limb `CanCollide`, Humanoid present | CanCollide on, destroy Humanoid + HRP (§2.3) |
| Kill knockback tiny | Push on death frame | One step later, once, on root (§2.4) |
| Bot deaths fling | Owner, impulse count/part/mass, state | §2.5 |
| Players can't push bodies | Server-owned | Hitter ownership with hysteresis (§3) |
| Impulse works once | Owner, leftover velocity | Apply on owner, reset velocity (§3) |
| Shots pass through debris | `CanQuery`/`CanCollide`, filters, group | §5.1 |
| Melee hits invisible boxes | Colliding helper, CanQuery ignored | Exclude folder or `RespectCanCollide` (§5.1) |
| Placement refused / "does nothing" | Include list, collider vs visual floor | Fix filter, tell client why (§5.2) |
| Physics ms high | `ContactsCount` delta, resting free parts | Collision groups, anchor, `BulkMoveTo` (§6) |
| Head won't fragment | Stock head mesh | Custom mesh or pre-made pieces (§2.3) |
