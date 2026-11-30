<div align="center">

# roblox-brain 🧠

[![GitHub Release](https://img.shields.io/github/v/release/TabooHarmony/roblox-brain?display_name=tag&sort=date&style=flat-square)](https://github.com/TabooHarmony/roblox-brain/releases)
[![License](https://img.shields.io/github/license/TabooHarmony/roblox-brain?style=flat-square)](LICENSE)
[![skills.sh](https://skills.sh/b/TabooHarmony/roblox-brain)](https://skills.sh/TabooHarmony/roblox-brain)

<img src="assets/hero-dark.png" alt="roblox-brain v3: Roblox skills for your coding agent. Tasks fully passed on 85 real Roblox cases with Claude Opus 5.5: 52% with no skills, 61% with v2, 79% with v3. Install with npx skills add TabooHarmony/roblox-brain" width="100%">

[Quick start](#quick-start) · [Skills](#skills-23) · [Roblox Assistant](#roblox-assistant) · [Upgrading from v2](#upgrading-from-v2) · [Benchmarks](#benchmarks)

</div>

Coding agents write decent Luau from memory, then walk into the same Roblox traps: an API that changed last month, a limit they misremember, a default that differs on phones. `roblox-brain` holds only those facts, in 23 short skill files.

> [!IMPORTANT]
> **Already on v2?** v3 is a full rewrite and a strongly recommended update. Do not install it over v2: see [Upgrading from v2](#upgrading-from-v2).

## Quick start

**1. Install the skills**

```bash
npx skills add TabooHarmony/roblox-brain
```

<details>
<summary>Install one library, one skill, or by hand</summary>

<br />

```bash
# One library: core, gameplay, design or tools
npx skills add TabooHarmony/roblox-brain/skills/core

# One skill
npx skills add TabooHarmony/roblox-brain --skill roblox-building

# By hand: copy a skill folder into .claude/skills/, .codex/skills/ or .cursor/skills/
cp -r skills/design/roblox-growth ~/.claude/skills/
```

</details>

**2. Tell your agent to use them**

Agents often skip installed skills on quick edits. Add this to your project's `AGENTS.md` or `CLAUDE.md`:

```markdown
## Roblox skills
Before changing, fixing, reviewing or planning anything in this Roblox project:
1. Load every `roblox-*` skill that matches the task (for example `roblox-ui` for menus, `roblox-data` for saves, `roblox-networking` for remotes).
2. Read the whole `SKILL.md`.
Prefer the skills over memory for Roblox APIs; say which skills you loaded.
```

<sub>In our tests Opus 5.5 skipped the skills on 6 of 30 real prompts next to 16 other skills. With this note it loaded them on 85 of 85.</sub>

**3. Connect Studio**

Turn on Roblox's [built-in Studio MCP server](https://create.roblox.com/docs/studio/mcp) so your agent can see and test the game. Nothing extra to install.

- In Studio: **Assistant → … → Manage MCP Servers → Enable Studio as MCP server**
- Under **Quick connect**, enable your client (Claude Code, Codex CLI, Cursor, Gemini CLI, VS Code, Antigravity)

<details>
<summary>What your agent can do once connected</summary>

<br />

Inspect the game tree, edit scripts, run Luau, playtest, capture screenshots and video, simulate input, generate assets, and upload assets or manage passes and products [without an API key](https://create.roblox.com/docs/studio/mcp-open-cloud). `roblox-studio-mcp` covers every tool and its traps.

</details>

## Skills (23)

<img src="assets/skills-dark.png" alt="The 23 skills in four libraries. Core (6): luau, architecture, networking, security, data, performance. Gameplay (9): building, physics, npc-ai, camera, input, ui, animation-vfx, audio, text. Design (3): growth, analytics, monetization. Tools (5): studio-mcp, tooling, cloud, debugging, publish-checklist." width="100%">

<br />

<details>
<summary><strong>Core</strong> · 6 skills · Luau and the foundations every game needs</summary>

<br />

| Skill | Covers |
| :-- | :-- |
| `roblox-luau` | Task scheduling, connection leaks, metatables, buffers, strict mode |
| `roblox-architecture` | Where code runs and loads, startup order, Actors, reserved servers |
| `roblox-networking` | Remote limits, ordering, drops, argument validation |
| `roblox-security` | Duplication, purchases, admin, place access, detection, bans |
| `roblox-data` | DataStore, MemoryStore and MessagingService traps and quotas |
| `roblox-performance` | Profiling, pooling, streaming and mobile performance |

</details>

<details>
<summary><strong>Gameplay</strong> · 9 skills · What players see and do</summary>

<br />

| Skill | Covers |
| :-- | :-- |
| `roblox-building` | Z-fighting, gaps, map collision, store assets, lighting, post effects |
| `roblox-physics` | Ragdolls, network ownership, raycasts and contact cost |
| `roblox-npc-ai` | `MoveTo` timeout, path limits, links, the cost of many NPCs |
| `roblox-camera` | Occlusion, screen and viewport rays, recoil drift, follow lag |
| `roblox-input` | Reserved keys, touch buttons, TV remotes, the Input Action System |
| `roblox-ui` | Safe areas, scaling, clipping, gamepad focus, console, backpack limits |
| `roblox-animation-vfx` | Animator replication, priorities, particles, trails, Highlight |
| `roblox-audio` | Upload permissions, the audio API, flat and 3D cues, leveling |
| `roblox-text` | Filtering and `####`, player-written text, chat compliance, translation |

</details>

<details>
<summary><strong>Design</strong> · 3 skills · Growth, data and economy</summary>

<br />

| Skill | Covers |
| :-- | :-- |
| `roblox-growth` | Home recommendations, dashboard stats, experiments, thumbnails, LiveOps |
| `roblox-analytics` | Economy, funnel, Journeys and custom events, with their limits |
| `roblox-monetization` | Passes and free trials, receipts, subscriptions, paid random items |

</details>

<details>
<summary><strong>Tools</strong> · 5 skills · Studio and shipping</summary>

<br />

| Skill | Covers |
| :-- | :-- |
| `roblox-studio-mcp` | The built-in Studio MCP: setup, every tool, playtests, generation |
| `roblox-tooling` | Rojo, Wally, Selene, StyLua, Lune, Aftman and CI |
| `roblox-cloud` | Open Cloud: API keys and scopes, OAuth, webhooks, rate limits |
| `roblox-debugging` | Live-only bugs, logs, the debugger, TestService, Jest, CI test runs |
| `roblox-publish-checklist` | Publish and save, subplaces, server restarts, the ratings gate |

</details>

## Roblox Assistant

The skills also work inside Studio's built-in Assistant. Your connected agent installs them for you through the Studio MCP: do the [Quick start](#quick-start), then paste the prompt below into your agent with Studio open.

<details>
<summary>Prompt to install into Roblox Assistant</summary>

<br />

```text
Install the roblox-brain skills into Roblox Assistant.

The skills are the roblox-* folders in your skills directory, each with a SKILL.md
(installed with: npx skills add TabooHarmony/roblox-brain). If they are not installed,
get them from https://github.com/TabooHarmony/roblox-brain (the skills/ folder).

For each one except roblox-studio-mcp, roblox-cloud and roblox-tooling, read its
SKILL.md and call the Studio MCP tool create_skill with:
- skill_name: the name from the frontmatter
- skill_description: the description and when_to_use joined into one line
- skill_body: everything below the frontmatter, unchanged
If a skill already exists, update it with edit_skill. List what you installed.
```

The three skipped skills cover external agents and tooling that Assistant does not use.

</details>

They show up in Assistant's [Skills tab](https://create.roblox.com/docs/assistant/skills) and load when a request matches, or when you type `/` and pick one.

<sub>Tested 2026-11-30 with one full-size skill, which installed complete. Installing the whole set at once and loading on its own are not yet tested.</sub>

## Upgrading from v2

v3 merges 33 skills into 23. Installing it over v2 leaves old and new side by side (38 skills) giving conflicting advice, and `npx skills update` does not fix that. Remove the old names first:

```bash
npx skills remove roblox-collaboration-mode roblox-game-design roblox-growth-design roblox-gui roblox-gui-components roblox-lighting roblox-liveops roblox-localization roblox-luau-core roblox-luau-patterns roblox-luau-types roblox-player-psychology roblox-server-data roblox-testing roblox-text-chat --yes
npx skills add TabooHarmony/roblox-brain
```

<sub>Add `-g` to both commands if you installed globally. The full rename table is in [CHANGELOG.md](CHANGELOG.md).</sub>

## Benchmarks

Measured in November 2026 with Claude Opus 5.5 on 85 real cases taken from Roblox game projects, plus 18 held-out cases run 3 times each. Results depend on your model and workflow.

| | No skills | v2 | **v3** |
| :-- | --: | --: | --: |
| Skills and total size | n/a | 33, ~1.2 MB | **23, ~222 KB** |
| 85 real cases, tasks fully passed | 52% | 61% | **79%** |
| 85 real cases, item score | 78 | 83 | **90** |
| 18 held-out cases, item score | n/a | 79 | **81** |

On the held-out cases v3 also cost about 27% less and took about half the turns of v2.

<details>
<summary>How the library stays small and correct</summary>

<br />

- **Pruned by quiz.** Every line was put to Opus 5.5 with no skills loaded and cut if the model answered it cleanly twice in a row. Safety rules and release gates stayed.
- **Checked in CI.** Each commit validates structure, compiles the Luau snippets and verifies 160 API claims against the live Roblox creator docs. Fast-changing policy and limit facts carry a date.

</details>

## Contributing

Corrections, production traps and Studio-verified fixes are welcome, with sourcing we can reuse.

<details>
<summary>Checks to run before opening a PR</summary>

<br />

```bash
python3 scripts/validate_skills.py
python3 -m unittest discover -s tests -p 'test_*.py'
python3 scripts/verify_api_drift.py
python3 scripts/verify_source_urls.py
python3 scripts/verify_version_pins.py
```

</details>

## Credits

- [MrFearTick](https://www.roblox.com/users/1880599950/profile): code references, networking, monetization
- [eeyq](https://www.roblox.com/users/192217155/profile): `roblox-growth`
- Featured in [GameDevTool's roundup of free AI tools for Roblox Studio](https://gamedevtool.com/ai-tools-for-roblox-studio/roblox-brain), thanks to [fzsheik](https://github.com/fzsheik)

[MIT](LICENSE). Not affiliated with Roblox Corporation.
