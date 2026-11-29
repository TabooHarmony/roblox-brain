---
name: roblox-luau
description: "Use when writing, fixing or reviewing Luau: task scheduling, coroutines, connections and leaks, metatables, buffers, types and strict mode."
when_to_use: "Also for Luau syntax or type errors, luau-lsp warnings, --!strict migration, errors that vanish, wait()/spawn/delay, duplicate handlers after respawn, memory leaks, yield across metamethod, wrong-width buffer reads, --!native not helping."
last_reviewed: 2026-11-28
sources:
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/reference/engine/libraries/task.yaml
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/reference/engine/libraries/coroutine.yaml
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/reference/engine/globals/RobloxGlobals.yaml
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/reference/engine/libraries/buffer.yaml
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/luau/native-code-gen.md
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/luau/metatables.md
  - https://create.roblox.com/docs/reference/engine/classes/Workspace
  - https://create.roblox.com/docs/reference/engine/classes/Instance
  - https://create.roblox.com/docs/reference/engine/classes/StringValue
  - https://create.roblox.com/docs/reference/engine/classes/EncodingService
  - https://raw.githubusercontent.com/luau-lang/luau/master/Bytecode/include/Luau/BytecodeBuilder.h
  - https://raw.githubusercontent.com/luau-lang/luau/master/VM/include/luaconf.h
  - https://raw.githubusercontent.com/luau-lang/rfcs/master/docs/syntax-string-interpolation.md
  - https://raw.githubusercontent.com/luau-lang/rfcs/master/docs/const-keyword.md
  - https://raw.githubusercontent.com/luau-lang/rfcs/master/docs/user-defined-type-functions.md
  - https://luau.org/library
  - https://devforum.roblox.com/t/sudden-return-type-error/4939413
  - https://devforum.roblox.com/t/how-to-make-array-return-a-union-type/4549941
  - original
---

# Roblox Luau

## When to Load

Luau where scheduling, cleanup, metatables, buffers or the type checker can bite. Run contexts, load order and `require` scope: `roblox-architecture`; hot paths: `roblox-performance`; luau-lsp/Selene/StyLua: `roblox-tooling`; bug hunts: `roblox-debugging`.

"Probed" = run on the Luau runtime or `luau-analyze` that date; "field case" = seen in the owner's projects.

## Traps and review checklist (symptom -> cause -> fix)

- **Error in background code vanishes** -> `coroutine.resume` catches it and returns `false, err`; an errored thread's status is `"dead"`, same as a finished one. `coroutine.wrap` re-raises into the caller. Check resume's first return, or start work with `task.spawn`.
- **Queued worker handles one job per run, budget never trips** -> `task.spawn` runs the function now, before the caller's next line; `task.defer` runs at the end of the current resumption cycle. Start batch workers with `task.defer` (field case, §1).
- **Loop slower than asked, or `local a, b = wait()`** -> deprecated `wait`/`spawn`/`delay` throttle (29 ms minimum, more under load); `wait` returns `(elapsed, engineTime)`. `task.wait(t)` resumes on the first due Heartbeat and returns elapsed only; `task.wait()` = `Heartbeat:Wait()`. Use the returned `dt`, not the requested time.
- **`task.cancel` raises** -> the running thread, or one that resumed another coroutine, can't be cancelled; don't rely on it failing either.
- **`attempt to yield across metamethod/C-call boundary`** -> `task.wait`, `WaitForChild` or an `*Async` call inside `__index`/`__newindex`; `pcall` in the hook can't fix it. Wait at the call site (probed 2026-10).
- **Duplicate handlers or growing memory after respawn** -> a `CharacterAdded` handler connects to something long-lived (`RunService`, `Players`, a remote, the `Player`) and never disconnects. `Destroy()` disconnects only that instance's connections, and old characters are destroyed only with `Workspace.PlayerCharacterDestroyBehavior` enabled. Track connections per owner, disconnect on `CharacterRemoving`/`Destroying`; `:Once()` for one-shots.
- **Weak-keyed Instance set reads empty while the parts exist** -> an Instance in the DataModel doesn't keep its Luau reference alive (metatables doc; field case). Use a strong table, remove on `Destroying`.
- **Grid lookup returns `nil`, no error** -> `Vector3` keys hash by value, `Vector2` keys by identity (field-measured). Key 2D cells by `Vector3.new(x, 0, z)`.
- **`table is already frozen` kills a module at require** -> re-freezing errors; `table.freeze`/`table.clone` are shallow and the clone is unfrozen. Freeze once at creation or check `table.isfrozen`.
- **Proxy table misbehaves** -> `__newindex` fires only for keys absent from raw storage; `pairs`, `table.insert`, `table.concat` read raw storage, there is no `__pairs` (generalized `for` uses `__iter`); `__eq` runs only when both sides share one handler, and even for `x == x` (probed 2026-10). Keep the proxy empty, data in a backing table.
- **Buffer data silently wrong** -> out-of-bounds errors, but an in-bounds wrong-width read succeeds (`readu16` on a `u32` slot), integer writes keep the low bits (`writeu8(b, 0, 300)` stores 44), `f32` rounds (probed 2026-10). Little-endian, 0-based. Keep offsets and widths in named helpers.
- **Decompression bomb from a client** -> `EncodingService:DecompressBuffer` trusts the size header (up to 1 GB). Call `GetDecompressedBufferSize` first; refuse `nil` or oversize.
- **Range check accepts garbage** -> `v < min or v > max` is false for NaN. Add `math.isnan(v)` to guards on client numbers.
- **`(x :: any)[i] = nil` calls the previous line** -> a line starting with `(` continues the last expression (field case). Cast through a local.
- **Interpolated string parse error** -> `{{` is rejected, escape as `\{`; `` print`hi {x}` `` without parentheses is illegal.
- **`--!native` gives no client speedup** -> it runs only for server scripts and Android clients; `getfenv`/`setfenv` and arguments violating annotated types drop to the interpreter; past the code-size limit the rest runs interpreted. Annotate hot `Vector3` params; no official speedup figure, measure (`roblox-performance`).

## Type checker traps

- **Type error "suddenly" in unchanged code** -> the solver switched: `Workspace.UseNewLuauTypeSolver` is a `RolloutState` and `Default` follows the engine rollout (`LuauTypeCheckMode` is strictness, not solver). Repro under both solvers.
- **New-solver syntax flagged unknown** -> `keyof`, `setmetatable<T, M>` as a type, `type function`, `read`/`write` properties need the new solver. Don't delete them to appease an old-solver tool, and don't add them to an old-solver project (there: `typeof(setmetatable({} :: Data, Class))`).
- **Missing key crashes, checker silent** -> `{ [K]: V }` types every read as `V`. Use `{ [K]: V? }` when keys can be absent (probed 2026-10).
- **Narrowed field wrong after a call** -> refinements on `t.field` are fragile and differ per solver. Copy to a local, narrow that.
- **`Not all codepaths ... return`** -> falling off the end returns zero values, not `nil`; write `return nil` (DevForum 2026-10).
- **`{ "a", "b" }` won't assign to `"a" | "b"`** -> the old solver widens string array literals. Declare the union once, annotate the array `{ Fruit }` (DevForum 2026-07).
- **Module values all `any`** -> computed `require` (loop over `GetChildren()`) gives `Unknown require` in strict. Write requires statically.

## Limits

| Item | Value |
|---|---|
| Registers / locals / upvalues per function | 255 / 200 / 200 (`Out of local registers`): split the function |
| Nested Luau calls / C-call depth | 20,000 / 200 |
| Legacy `wait`/`spawn`/`delay` | 29 ms minimum |
| `task.wait` resolution | next due Heartbeat |
| `buffer.create` | 1 GiB max |
| `StringValue.Value` | 200,000 chars (`String too long`) |
| Native codegen | 64K instructions/block, 32K blocks/function, 1M instructions/script, plus a memory cap |

## What changed

| Change | Use now |
|---|---|
| `tick()` (untagged; off up to 1 s, varies by time zone/OS) | `os.clock()`, `os.time()`/`DateTime`, `workspace:GetServerTimeNow()` |
| `const` (Luau 0.711) <!-- temporal: 2026-03 --> | freezes the binding, not the table; older linters reject it |
| `buffer.readvectorf32x3`/`writevectorf32x3`, `readvectorf32x2`/`writevectorf32x2` <!-- temporal: 2026-11 --> | `Vector3` as f32; `x2` reads Z as 0 |
| `vector.lerp(a, b, t)` | library form; `Vector3` uses `:Lerp` |
| `coroutine.finally(co, cb)` <!-- temporal: 2026-10 --> | cleanup on `"finished"`/`"error"`/`"cancelled"`; errors on a dead or `wrap` coroutine |
| `EncodingService` <!-- temporal: 2026-08 --> | `Base64Encode`, `CompressBuffer` (Zstd), `ComputeStringHash` (not for passwords) on buffers |

## 1. Frame-sliced work (field-measured)

- Start a budgeted queue with `task.defer`; check the budget inside each step, not between big steps (worst frame 310 -> 57 ms).
- Clamp `dt` (e.g. 0.1 s) in accumulating timers: one long setup frame "settled" every body at once.
- A system pinned at its budget with 0 completions is a stuck loop: count completions, add a no-progress guard.
- `task.delay(0, ...)` from a paced start-up lands on top of the next system; push it clearly past start-up.
