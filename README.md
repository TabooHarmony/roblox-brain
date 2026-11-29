<div align="center">

# roblox-brain 🧠

**The Roblox Studio knowledge your coding agent is missing.**

[![GitHub Release](https://img.shields.io/github/v/release/TabooHarmony/roblox-brain?display_name=tag&sort=date)](https://github.com/TabooHarmony/roblox-brain/releases)
[![License](https://img.shields.io/github/license/TabooHarmony/roblox-brain)](LICENSE)
[![skills.sh](https://skills.sh/b/TabooHarmony/roblox-brain)](https://skills.sh/TabooHarmony/roblox-brain)

<img src="assets/before-after.png" alt="Side-by-side examples of Roblox code without and with roblox-brain: shop menu on phones, cheater-proof purchases, saving progress, and server memory over time" width="100%">

<sub><em>These are illustrative examples. Results depend on your model and how you use it.</em></sub>

</div>

## Pick a skill set for your agent

| | Library | Skills | For |
| :-- | :-- | --: | :-- |
| 🧱 | **Core** | 10 | Luau, architecture, networking, security, data, performance |
| 🎮 | **Gameplay** | 12 | Building, physics, NPCs, camera, input, GUI, and presentation |
| 🎨 | **Design** | 6 | Game design, player behavior, growth, analytics, monetization |
| 🛠️ | **Tools** | 6 | Studio MCP, project tooling, Open Cloud, publishing |

Each skill has a short entry point and a deeper reference with examples and API details.
Start with **Core** for general development work. Add the others when the task calls for them.

## Install

**All 33 skills:**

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

Manual install: copy the **whole skill directory** into your agent's skills folder, so any `references/` files come with it. For example: `cp -r skills/design/roblox-growth-design ~/.claude/skills/`. This also works with `.codex/skills/` and `.cursor/skills/`.

## Make your agent use the skills

Installed skills only help if the agent loads them. Many agents pick skills from their descriptions alone and will skip them on a quick edit. Add this to your game project's `AGENTS.md` (Codex, Cursor, Gemini, Copilot and most others) or `CLAUDE.md` (Claude Code):

```markdown
## Roblox skills
Before changing, fixing, reviewing or planning anything in this Roblox project:
1. Load every `roblox-*` skill that matches the task (for example `roblox-gui` for menus, `roblox-data` for saves, `roblox-networking` for remotes).
2. Read the whole `SKILL.md`, and any `references/` file it points to for the part you are working on.
Prefer the skills over memory for Roblox APIs; say which skills you loaded.
```

Ask the agent which skills it loaded when a result looks like it ignored them.

## Skills (33)

Expand a library to see its skills. The full-repo install includes all four.

<details>
<summary><strong>🧱 Core</strong> · 10 skills · Luau and development foundations</summary>

| Skill | Covers |
| :-- | :-- |
| `roblox-luau-core` | Luau syntax, tables, control flow, string patterns, scope, closures, idioms, and language traps |
| `roblox-luau-types` | Types, generics, narrowing, inference, sealed/unsealed tables, exports, and Roblox-aware typing |
| `roblox-luau-patterns` | Module boundaries, object lifecycles, signals, scheduling, fallible calls, and cleanup |
| `roblox-architecture` | Feature ownership, runtime location, dependencies, startup, and client/server authority |
| `roblox-networking` | Server-authoritative networking, remote validation, rate limits, and exploit resistance |
| `roblox-security` | Anti-exploit design, movement, remote, economy, and data hardening |
| `roblox-data` | Player persistence, schemas, migrations, retries, session ownership, and budgets |
| `roblox-server-data` | OrderedDataStore, MessagingService, global state, and cross-server coordination |
| `roblox-performance` | Profiling, optimization, pooling, streaming, and mobile performance |

</details>

<details>
<summary><strong>🎮 Gameplay</strong> · 12 skills · What players see and do</summary>

| Skill | Covers |
| :-- | :-- |
| `roblox-building` | Geometry, maps, props, generated assets, and build verification |
| `roblox-physics` | Ragdoll, ownership, raycast and contact-cost traps, with a fix checklist |
| `roblox-npc-ai` | Pathfinding, state machines, detection, spawning, and network ownership |
| `roblox-camera` | Camera types, CFrame math, custom controllers, cutscenes, and screen shake |
| `roblox-input` | Keyboard, mouse, gamepad, touch, and action binding |
| `roblox-gui` | UI layout: containers, scale, safe areas, mobile-first, console and TV, gamepad focus, cross-device checks |
| `roblox-gui-components` | Menus, shops, dialogs, HUD widgets, text entry, lists, UI effects, reactive UI, and open/close lifecycle |
| `roblox-animation-vfx` | Animations, particles, beams, trails, tweens, and camera feedback |
| `roblox-lighting` | Lighting, atmosphere, post-processing, and day/night cycles |
| `roblox-audio` | SoundService, spatial audio, music systems, and SFX |
| `roblox-localization` | Translation tables, locale handling, and auto-translation |
| `roblox-text-chat` | TextChatService channels, commands, bubble chat, filtering, platform-integrated chat, and legacy migration |

</details>

<details>
<summary><strong>🎨 Design</strong> · 6 skills · Play, retention, and economy</summary>

| Skill | Covers |
| :-- | :-- |
| `roblox-game-design` | Core loops, tutorials, levels, economy structure, and game feel |
| `roblox-player-psychology` | First-minute psychology, reward schedules, pricing, RNG/pity, and community loops |
| `roblox-growth-design` | Diagnosing stats, discovery, Home recommendations, retention, experiments, and Kids & Select |
| `roblox-liveops` | LiveOps cadence, events, season passes, sponsored ads, and packaging (icons, thumbnails, titles) |
| `roblox-analytics` | Custom events, economy tracking, funnels, first-session traces, and event taxonomy |
| `roblox-monetization` | Game Passes, Developer Products, receipts, subscriptions, and policy checks |

</details>

<details>
<summary><strong>🛠️ Tools</strong> · 6 skills · Studio and shipping</summary>

| Skill | Covers |
| :-- | :-- |
| `roblox-studio-mcp` | The built-in Studio MCP: setup, every tool, playtests, AI generation, Open Cloud without an API key |
| `roblox-tooling` | External third-party tooling such as Rojo, Wally, Selene, StyLua, Lune, Aftman, and CI |
| `roblox-testing` | Testable code, the native TestService framework, Jest Lua and Lune, multi-client playtests, and CI tests |
| `roblox-cloud` | Open Cloud REST APIs, API keys, OAuth, webhooks, and token lifecycle |
| `roblox-debugging` | Systematic bug hunting: reproduce, isolate client and server, logs, debugger, profilers, verify fixes |
| `roblox-publish-checklist` | Change-scoped release gates, evidence, dashboard checks, and rollback readiness |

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
- [eeyq](https://www.roblox.com/users/192217155/profile): content and references for `roblox-growth-design`

## Featured in

- [GameDevTool's roundup of free AI tools for Roblox Studio](https://gamedevtool.com/ai-tools-for-roblox-studio/roblox-brain), thanks to [fzsheik](https://github.com/fzsheik)

## License

MIT
