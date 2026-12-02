# AGENTS.md: Guide for AI Agents and Contributors

## What This Repo Is

`roblox-brain` is a skills-only repository for AI coding agents working with Roblox Studio. 23 curated skills in four libraries (`core`, `gameplay`, `design`, `tools`), covering Luau, Roblox engine APIs, architecture, growth, security, monetization, localization, and workflow. Distributed via `npx skills add TabooHarmony/roblox-brain`; install a single library with `npx skills add TabooHarmony/roblox-brain/skills/core` (or another library path).

No plugin code. No build system. No npm package. Just SKILL.md files.

## Architecture: One File per Skill

Hosts discover skill names and descriptions from each `SKILL.md`, then load the one that fits. In v3 that file is the whole skill (max 12,000 chars, the `when_to_use` line not counted). It holds only what a strong model gets wrong without it: traps, exact limits, what changed recently, and a review checklist (symptom -> check -> fix), with the most important facts at the top.

Why one file: in the 2026-11 probe, facts that sat in an unread `references/full.md` were missed, and answers that did read a long reference came out broad and hedged.

A `references/` folder is allowed only by exception (for example a long source file): `SKILL.md` must link every file in it, and each stays under 50,000 chars.

The README is the human-facing catalogue. Skill hosts discover the individual `SKILL.md` files directly.

```
skills/gameplay/roblox-physics/
└── SKILL.md              ← the whole skill (under 12,000 chars)
```

## Skill File Structure

Every SKILL.md must have:

```yaml
---
name: roblox-<name>
description: >
  One-line description, under 150 chars.
when_to_use: "Optional trigger phrases: the words users type when they need this skill (fix, change, review, audit, symptoms), under 300 chars."
last_reviewed: YYYY-MM-DD
sources:
  - https://create.roblox.com/docs/...    # or [original] for synthesis
---

# Skill Title

## Scope

1-2 sentences on what the skill covers and where neighbouring topics live (cross-refs in backticks), plus any evidence legend ("Field case" = ...). Hosts never read the body when choosing a skill: trigger phrases go in `description` and `when_to_use`.

## Traps

The highest-value traps, one line each, ideally symptom -> cause -> fix. Studio-verified or field-measured facts keep their date.

## Limits

Exact numbers models misremember: quotas, caps, defaults, measured costs. One tight table.

## Review checklist

Symptom -> what to check -> fix (may be merged into Traps when every trap is symptom-led).

## 1. <Detail section>

Numbered sections for the evidence and short snippets the top sections point to (`roblox-physics` §2). Code examples in ```luau blocks, only when the trap is the code.
```

**Required sections**: `## Scope`
**Banned sections**: `## Overview`, `## 1. Overview`, `## Full Reference`

## Adding a New Skill

1. Create `skills/<core|gameplay|design|tools>/roblox-<name>/SKILL.md` following the structure above (one file, under 12,000 chars)
2. Add a row to `README.md` in the appropriate skills table and update the skill counts
3. Run `python3 scripts/validate_skills.py`: must pass
4. If the skill makes API claims, add focused entries to `scripts/api_drift_registry.yaml`

## Validation

Run `python3 scripts/validate_skills.py` before committing. Checks:
- SKILL.md under 12,000 chars (the `when_to_use` line is not counted); any exception file under `references/` under 50,000
- `when_to_use`, when present, is a non-empty string under 300 chars
- Description under 150 chars
- Required frontmatter: name, description, last_reviewed, sources
- sources field is not empty (use `[original]` for synthesis)
- `## Scope` section present (an old `## When to Load` heading fails with a rename hint)
- No `## Overview` or `## 1. Overview` in SKILL.md
- No `## Full Reference` in SKILL.md
- No ```lua code blocks (use ```luau)
- Cross-references (`` `roblox-X` `` in backticks) point to existing skills

Additional CI checks:
- `python3 scripts/verify_api_drift.py`: API claims against live Roblox creator-docs
- `python3 scripts/verify_source_urls.py`: source URLs are reachable
- `python3 scripts/verify_version_pins.py`: tool version pins (non-blocking)

CI runs on all branches (`.github/workflows/ci.yml`).

## Sourcing Rules

- All skill content must trace to a real source: official Roblox creator-docs, repositories with a compatible license or explicit reuse permission, or original work
- Training-data-only content is unacceptable. Verify API references against current docs
- Track sources in the `sources:` frontmatter field
- Use `sources: [original]` for synthesis/opinion/design heuristics
- When reusing material from external repos, preserve attribution and license terms alongside the material; never copy without permission
- Use `raw.githubusercontent.com` URLs (not `github.com/blob/`) for source links
- Mark temporal claims with event dates: `<!-- temporal: 2026-06 -->`

## Conventions

- Descriptions must trigger on changing, fixing, debugging, reviewing and auditing, not only on building. Hosts match the user's words against `description` + `when_to_use`, and bug reports rarely say "implement". Put the main use case first, and put the symptoms users describe ("overlaps on mobile", "data not saving") in `when_to_use`.

- Luau code blocks use ```luau (not ```lua)
- API names in backticks: `UserInputService`, `RemoteEvent`
- Cross-skill references in backticks: `` `roblox-networking` ``, `` `roblox-data` ``
- Last reviewed date: update when you verify content against current docs
- Keep each line only if a strong model would get it wrong without it; cut tutorials, API overviews and patterns models already write
- Mark illustrative reference code as illustrative and require project-specific verification
- No orphaned reference files; `SKILL.md` links every file under `references/`

## Key Files

| File | Purpose |
|------|---------|
| `skills/{core,gameplay,design,tools}/*/SKILL.md` | The whole skill |
| `scripts/validate_skills.py` | Validation script for skill structure |
| `scripts/verify_api_drift.py` | API drift checker against live creator-docs |
| `scripts/verify_source_urls.py` | Source URL reachability checker |
| `scripts/verify_version_pins.py` | Tool version pin monitor (non-blocking) |
| `scripts/mirror_creator_docs.py` | Refresh the local docs cache for API checks |
| `scripts/api_drift_registry.yaml` | Registry of API claims to verify |
| `requirements.txt` | Python dependencies (pyyaml) |
| `.github/workflows/ci.yml` | CI: validation + drift + source URLs + install test |

## What NOT to Do

- Don't add plugin code, build systems, or npm packaging (this is skills-only)
- Don't write skills from training data without verifying against current Roblox docs
- Don't break cross-references when renaming or splitting skills
- Don't commit without running `python3 scripts/validate_skills.py`
- Don't leave `sources: []`: use `[original]` for synthesis
- Don't use ```lua; use ```luau
- Don't add `## Overview` sections; start with `## Scope`, then `## Traps`
- Don't split a skill into SKILL.md + a reference file; keep it one file unless a reference file is truly needed
- Don't use `github.com/blob/` URLs; use `raw.githubusercontent.com`
