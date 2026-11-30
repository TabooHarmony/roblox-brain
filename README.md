<div align="center">

# roblox-brain 🧠

**The Roblox Studio traps, limits, and recent API changes your coding agent still misses.**

[![GitHub Release](https://img.shields.io/github/v/release/TabooHarmony/roblox-brain?display_name=tag&sort=date&style=flat-square)](https://github.com/TabooHarmony/roblox-brain/releases)
[![License](https://img.shields.io/github/license/TabooHarmony/roblox-brain?style=flat-square)](LICENSE)
[![skills.sh](https://skills.sh/b/TabooHarmony/roblox-brain)](https://skills.sh/TabooHarmony/roblox-brain)

[Quick Start](#quick-start) · [Upgrading from v2](#upgrading-from-v2) · [Studio MCP](#studio-connection) · [Skills (23)](#skills-23) · [Benchmarks](#benchmarks)

<br />

<img src="assets/hero-dark.png" alt="roblox-brain v3: Roblox skills for your coding agent. Tasks fully passed on 85 real Roblox cases with Claude Opus 5.5: 52% with no skills, 61% with v2, 79% with v3. Install with npx skills add TabooHarmony/roblox-brain" width="100%">

<sub><em>Tested on 85 real Roblox cases with Claude Opus 5.5. Results depend on your model and workflow.</em></sub>

</div>

<br />

> [!IMPORTANT]
> **Upgrading from v2?** Do not run `npx skills update` or install over v2 directly (it leaves 38 conflicting skills). Run the 2-line clean upgrade under [Upgrading from v2](#upgrading-from-v2).

## Quick Start

### 1. Install the skills

```bash
# All 23 skills (recommended)
npx skills add TabooHarmony/roblox-brain

# Or one library (core, gameplay, design, tools) or a single skill
npx skills add TabooHarmony/roblox-brain/skills/core
npx skills add TabooHarmony/roblox-brain --skill roblox-building
```

<details>
<summary>Manual install (copying folders directly)</summary>

Copy the full skill folder into your agent's skills directory (`.claude/skills/`, `.codex/skills/`, or `.cursor/skills/`):

```bash
cp -r skills/design/roblox-growth ~/.claude/skills/
```

</details>

### 2. Make your agent load them

Agents often skip installed skills on quick edits, especially next to other skills (Opus 5.5 skipped them on **6 of 30** real Roblox prompts next to 16 other skills; adding this note brought loading to **85 of 85**). Drop this into your project's `AGENTS.md` or `CLAUDE.md`:

```markdown
## Roblox skills
Before changing, fixing, reviewing or planning anything in this Roblox project:
1. Load every `roblox-*` skill that matches the task (for example `roblox-ui` for menus, `roblox-data` for saves, `roblox-networking` for remotes).
2. Read the whole `SKILL.md`.
Prefer the skills over memory for Roblox APIs; say which skills you loaded.
```

### Upgrading from v2

v3 consolidates 33 skills into 23 single-file skills (~1.2 MB down to ~222 KB) and removes `roblox-collaboration-mode`. Remove the old names first, then install v3:

```bash
npx skills remove roblox-collaboration-mode roblox-game-design roblox-growth-design roblox-gui roblox-gui-components roblox-lighting roblox-liveops roblox-localization roblox-luau-core roblox-luau-patterns roblox-luau-types roblox-player-psychology roblox-server-data roblox-testing roblox-text-chat --yes
npx skills add TabooHarmony/roblox-brain
```

Add `-g` to both commands if you installed globally. See [CHANGELOG.md](CHANGELOG.md) for the full old-to-new rename table.

## Studio connection

Connect your agent with Roblox's **[built-in Studio MCP server](https://create.roblox.com/docs/studio/mcp)**. Nothing extra to install:

1. In Studio, open **Assistant → … → Manage MCP Servers** and turn on **Enable Studio as MCP server**.
2. Under **Quick connect**, enable your client (Claude Code, Claude Desktop, Codex CLI, Cursor, Gemini CLI, VS Code, or Antigravity).

Your agent can inspect the game tree, edit scripts, run Luau, playtest, capture screenshots and video, simulate input, generate assets, and call `open_cloud_invoke` to upload assets or manage passes and products [without an API key](https://create.roblox.com/docs/studio/mcp-open-cloud). `roblox-studio-mcp` covers every tool, trap, and permission.

## Skills (23)

Each skill is one tight file (max 12,000 chars) focused on traps, exact limits, recent changes, and review checklists. Start with **Core** or install all four libraries.

| | Library | Skills | Covers |
| :-- | :-- | --: | :-- |
| 🧱 | **Core** | 6 | Luau, architecture, networking, security, data, performance |
| 🎮 | **Gameplay** | 9 | Building and lighting, physics, NPCs, camera, input, UI, animation/VFX, audio, text |
| 🎨 | **Design** | 3 | Growth, analytics, monetization |
| 🛠️ | **Tools** | 5 | Studio MCP, project tooling, Open Cloud, debugging and testing, publishing |

<details>
<summary><strong>🧱 Core</strong> · 6 skills · Luau and development foundations</summary>

| Skill | Covers |
| :-- | :-- |
| `roblox-luau` | Luau traps: task scheduling, coroutine errors, connection leaks, metatables, buffers, type solver and strict-mode gotchas, limits, what changed |
| `roblox-architecture` | Where code runs and loads: RunContext, script containers, startup order, `require` scope, Actors, packages, teleports and reserved servers |
| `roblox-networking` | Remote and replication traps: limits, ordering, drops, argument validation, hit tolerances, client-triggered instances |
| `roblox-security` | Exploits beyond one remote: duplication, purchases, admin, place access, leaks, detection, bans, device trust, audit |
| `roblox-data` | DataStore, OrderedDataStore, MemoryStore and MessagingService traps, quotas, and what changed |
| `roblox-performance` | Profiling, optimization, pooling, streaming, and mobile performance |

</details>

<details>
<summary><strong>🎮 Gameplay</strong> · 9 skills · What players see and do</summary>

| Skill | Covers |
| :-- | :-- |
| `roblox-building` | World-building traps: z-fighting, gaps, map collision, store-asset scripts, EditableMesh budget, Studio MCP generators, lighting tech, post effects |
| `roblox-physics` | Ragdoll, ownership, raycast and contact-cost traps, with a fix checklist |
| `roblox-npc-ai` | NPC traps: MoveTo timeout, path limits and agent defaults, costs, modifiers and links, Blocked handling, ownership, streaming, many-NPC cost |
| `roblox-camera` | Camera traps: occlusion and raycast verification, screen vs viewport rays, server-only camera settings, orthographic beta, recoil drift, render order, follow lag |
| `roblox-input` | Input traps: reserved default keys, touch action buttons, PreferredInput and TV remotes, menu gating and cancel paths, locked mouse, button glyphs, Input Action System |
| `roblox-ui` | UI traps: safe areas and canvas measurement, scaling, clipping and CanvasGroup, gamepad focus, console/TV, orientation, backpack limits, UI API quirks |
| `roblox-animation-vfx` | Animator playback and replication, priorities, Animation Graphs, particles, trails, Highlight |
| `roblox-audio` | Audio traps: upload permissions and limits, audio API listener and wiring, flat vs 3D cues, clipping, slicing and timing, leveling, acoustic simulation |
| `roblox-text` | Text traps: filtering and `####`, player-written text, chat compliance and delivery, platform-integrated chat, translation capture and parameters |

</details>

<details>
<summary><strong>🎨 Design</strong> · 3 skills · Growth, data, and economy</summary>

| Skill | Covers |
| :-- | :-- |
| `roblox-growth` | Home recommendations, dashboard stats, the Kids & Select gate, experiments, ads, thumbnails, and LiveOps |
| `roblox-analytics` | AnalyticsService economy, funnel, Journeys and custom events: limits, custom fields, dashboard traps |
| `roblox-monetization` | Passes and free trials, Developer Product receipts, subscriptions, paid random items and policy, social-reward limits |

</details>

<details>
<summary><strong>🛠️ Tools</strong> · 5 skills · Studio and shipping</summary>

| Skill | Covers |
| :-- | :-- |
| `roblox-studio-mcp` | The built-in Studio MCP: setup, every tool, playtests, AI generation, Open Cloud without an API key |
| `roblox-tooling` | External third-party tooling such as Rojo, Wally, Selene, StyLua, Lune, Aftman, and CI |
| `roblox-cloud` | Open Cloud from outside Studio: API key expiry and scopes, OAuth tokens, webhook signatures, rate limits, HttpService, secrets, place publishing |
| `roblox-debugging` | Bug hunting and tests: live-only bugs, Studio vs live gaps, logs, debugger, TestService, Jest, CI test runs |
| `roblox-publish-checklist` | Publish vs save, places and subplaces, server restarts, asset uploads, ratings gate, owner approval |

</details>

## Benchmarks

Evaluated in November 2026 on **85 real cases** mined from Roblox game projects (Claude Opus 5.5), plus **18 held-out cases** run 3 times each:

| Metric | No skills | v2 | **v3** |
| :-- | --: | --: | --: |
| Skills / total size | n/a | 33 / ~1.2 MB | **23 / ~222 KB** |
| 85 real cases (item score) | 78 | 83 | **90** |
| 85 real cases (full pass rate) | 52% | 61% | **79%** |
| 18 held-out cases (3 runs each) | n/a | 79 | **81** (~27% lower cost, ~half the turns) |

- **Line-quiz pruned:** every line was asked of Opus 5.5 unaided and cut if answered cleanly in 2 of 2 samples; write-time safety rules and release gates stayed.
- **Verified in CI:** validates structure, compiles Luau snippets, verifies **160 API claims** against live Roblox Creator Hub docs, and dates fast-changing policy/limit facts.

## Contributing

Corrections, production traps, and Studio-verified fixes with compatible sourcing are welcome. Before opening a PR:

```bash
python3 scripts/validate_skills.py
python3 -m unittest discover -s tests -p 'test_*.py'
python3 scripts/verify_api_drift.py
python3 scripts/verify_source_urls.py
python3 scripts/verify_version_pins.py
```

---

**Contributors:** [MrFearTick](https://www.roblox.com/users/1880599950/profile) (code references, networking, monetization) · [eeyq](https://www.roblox.com/users/192217155/profile) (`roblox-growth`)

**Featured in:** [GameDevTool's roundup of free AI tools for Roblox Studio](https://gamedevtool.com/ai-tools-for-roblox-studio/roblox-brain) (thanks [fzsheik](https://github.com/fzsheik)) · **License:** [MIT](LICENSE)
