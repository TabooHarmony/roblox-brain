<div align="center">

# roblox-brain 🧠

**The Roblox Studio knowledge your coding agent is missing.**

[![GitHub Release](https://img.shields.io/github/v/release/TabooHarmony/roblox-brain?display_name=tag&sort=date)](https://github.com/TabooHarmony/roblox-brain/releases)
[![License](https://img.shields.io/github/license/TabooHarmony/roblox-brain)](LICENSE)
[![skills.sh](https://skills.sh/b/TabooHarmony/roblox-brain)](https://skills.sh/TabooHarmony/roblox-brain)

<img src="assets/before-after.png" alt="Side-by-side examples of Roblox code without and with roblox-brain: shop menu on phones, cheater-proof purchases, saving progress, and server memory over time" width="100%">

<sub><em>These are illustrative examples. Results depend on your model and how you use it.</em></sub>

</div>

> [!IMPORTANT]
> **v3.0 is a ground-up rewrite** — 33 skills became 23 single-file skills (~1.2 MB → ~222 KB), tested on 85 real Roblox cases (61% → 79% full-pass rate, ~27% lower cost, ~half the turns on held-out cases). Covers the Dec 2, 2026 Game Pass Free Trials trap, built-in Studio MCP, and removes `roblox-collaboration-mode`. **Already on v2?** `npx skills update` will not cleanly migrate you — follow [Upgrading from v2](#upgrading-from-v2) first.

## Pick a skill set for your agent

| | Library | Skills | For |
| :-- | :-- | --: | :-- |
| 🧱 | **Core** | 6 | Luau, architecture, networking, security, data, performance |
| 🎮 | **Gameplay** | 9 | World building and lighting, physics, NPCs, camera, input, UI, and presentation |
| 🎨 | **Design** | 3 | Growth, analytics, monetization |
| 🛠️ | **Tools** | 5 | Studio MCP, project tooling, Open Cloud, debugging and testing, publishing |

Each skill is one short file: the traps, exact limits and recent changes a strong model gets wrong without it.
Start with **Core** for general development work. Add the others when the task calls for them.

## Install

**All 23 skills:**

```bash
npx skills add TabooHarmony/roblox-brain
```

**One library:**

```bash
npx skills add TabooHarmony/roblox-brain/skills/core
# or: gameplay, design, tools
```

**One skill:**

```bash
npx skills add TabooHarmony/roblox-brain --skill roblox-building
```

### Upgrading from v2

Installing v3 leaves your old v2 skills in place next to the new ones, and they give conflicting advice (an install of v3 over v2 ended up with 38 skills, not 23). Remove the old names first, then add v3:

```bash
npx skills remove roblox-collaboration-mode roblox-game-design roblox-growth-design roblox-gui roblox-gui-components roblox-lighting roblox-liveops roblox-localization roblox-luau-core roblox-luau-patterns roblox-luau-types roblox-player-psychology roblox-server-data roblox-testing roblox-text-chat --yes
npx skills add TabooHarmony/roblox-brain
```

Add `-g` to both commands if you installed globally. `npx skills update` refreshes skills you already have, but it doesn't remove renamed ones or add new ones. The [CHANGELOG](CHANGELOG.md) maps each old name to its new one.

Manual install: copy the **whole skill directory** into your agent's skills folder, so any `references/` files come with it. For example: `cp -r skills/design/roblox-growth ~/.claude/skills/`. This also works with `.codex/skills/` and `.cursor/skills/`.

## Make your agent use the skills

Installed skills only help if the agent loads them. Many agents pick skills from their descriptions alone and will skip them on a quick edit, more often when many other skills are installed: in our 2026-11 test on 30 real Roblox requests, Claude Opus 5.5 loaded no skill on 2 of 30 with only these skills installed and on 6 of 30 next to 16 other skills; with the note below it loaded one on 85 of 85. Add this to your game project's `AGENTS.md` (Codex, Cursor, Gemini, Copilot and most others) or `CLAUDE.md` (Claude Code):

```markdown
## Roblox skills
Before changing, fixing, reviewing or planning anything in this Roblox project:
1. Load every `roblox-*` skill that matches the task (for example `roblox-ui` for menus, `roblox-data` for saves, `roblox-networking` for remotes).
2. Read the whole `SKILL.md`.
Prefer the skills over memory for Roblox APIs; say which skills you loaded.
```

Ask the agent which skills it loaded when a result looks like it ignored them.

## Skills (23)

Expand a library to see its skills. The full-repo install includes all four.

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

## How it works

An agent discovers the skill descriptions and loads the relevant `SKILL.md`. Each skill is one file: the traps, exact limits, recent changes and review checklist that agents get wrong without it, with the most important facts at the top. A skill keeps a `references/` folder only by exception, for material too long for the one file:

```text
skills/gameplay/roblox-physics/
└── SKILL.md              # traps, limits, review checklist, details
```

The guidance draws on Roblox Creator Hub documentation, compatible external tools, and original synthesis.

## Studio connection

Connect your agent to Studio with the **[Roblox Studio MCP server](https://create.roblox.com/docs/studio/mcp)** that ships with Studio. There's nothing to install:

1. In Studio, open **Assistant -> … -> Manage MCP Servers** and turn on **Enable Studio as MCP server**.
2. Under **Quick connect**, turn on your client (Claude Code, Claude Desktop, Codex CLI, Cursor, Gemini CLI, VS Code or Antigravity).

Your agent can then read and edit scripts, explore the game tree, run Luau, playtest, take screenshots and video, simulate input, generate meshes, textures, scenes and animations, and insert assets. With `open_cloud_invoke` it can also upload assets and create developer products and game passes [without an API key](https://create.roblox.com/docs/studio/mcp-open-cloud). You choose which permissions it gets for each game. `roblox-studio-mcp` covers the tools, the traps and the permission model.

## Contributing

Corrections, production patterns, and examples with compatible sourcing are welcome. Keep skills focused and practical. Before opening a PR, run:

```bash
python3 scripts/validate_skills.py
python3 -m unittest discover -s tests -p 'test_*.py'
python3 scripts/verify_api_drift.py
python3 scripts/verify_source_urls.py
python3 scripts/verify_version_pins.py
```

## Contributors

- [MrFearTick](https://www.roblox.com/users/1880599950/profile): code references, networking, and monetization expansion
- [eeyq](https://www.roblox.com/users/192217155/profile): content and references for `roblox-growth`

## Featured in

- [GameDevTool's roundup of free AI tools for Roblox Studio](https://gamedevtool.com/ai-tools-for-roblox-studio/roblox-brain), thanks to [fzsheik](https://github.com/fzsheik)

## License

MIT
