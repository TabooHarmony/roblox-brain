---
name: roblox-growth
description: "Use when diagnosing or fixing Roblox growth: Home recommendations, dashboard stats, Kids & Select gate, experiments, ads, thumbnails, LiveOps."
when_to_use: "Also when CCU, D1/D7, playtime or Home impressions drop, a game is stuck at 16+, ad CPP or CTR looks wrong, a thumbnail test is unclear, planning an update, event or A/B test, or auditing why a game isn't growing."
last_reviewed: 2026-11-28
sources:
  - https://create.roblox.com/docs/discovery
  - https://create.roblox.com/docs/discovery-faq
  - https://create.roblox.com/docs/production/publishing/kids-and-select
  - https://create.roblox.com/docs/production/publishing/publish-games-and-places
  - https://create.roblox.com/docs/production/analytics/acquisition
  - https://create.roblox.com/docs/production/experiments
  - https://create.roblox.com/docs/production/configs
  - https://create.roblox.com/docs/production/promotion/ads-manager
  - https://create.roblox.com/docs/cloud/guides/advertising
  - https://create.roblox.com/docs/production/publishing/thumbnails
  - https://create.roblox.com/docs/production/publishing/experience-icons
  - https://create.roblox.com/docs/cloud/guides/experience-icons-and-thumbnails
  - https://create.roblox.com/docs/production/promotion/experience-events
  - https://create.roblox.com/docs/production/promotion/experience-notifications
  - https://create.roblox.com/docs/production/game-design/liveops-essentials
  - https://create.roblox.com/docs/production/game-design/season-pass-design
  - original
---

# Roblox Growth

## Scope

Growth diagnosis (why a game isn't growing) and planning: ads, thumbnails, experiments and LiveOps. Event instrumentation: `roblox-analytics`. Products and purchase policy: `roblox-monetization`. Release gates and content ratings: `roblox-publish-checklist`.

Facts below were checked against the creator-docs on 2026-11-25 unless marked "field report" (operator experience, not platform rules).

## Traps (symptom -> cause -> fix)

- "All-ages game gets no kids" -> new all-ages games reach only age-checked 16+ users until **100 unique plays by highly engaged age-checked users within 60 days** (evaluated hourly; was 250 until Nov 2026). Track it in Creator Hub > game > Publish Settings > **Manage Audience**. Clearing it only widens the audience: ranking still runs on the §1 signals. **25** is a separate fee-refund number, not the gate (§2). <!-- temporal: 2026-11 -->
- "My ads boosted my Home ranking" / "ads hurt it" -> neither: Home ranking (RFY) uses only users acquired organically from Home recommendations; ads, search, friends and socials feed only retrieval. Ad traffic is a seed cohort, not a ranking fix (§1).
- Ad spend/impressions/clicks "not in any API" -> they are: Analytics Query API `SponsoredAdsClicks`, `SponsoredAdsImpressions`, `SponsoredAdsSpendUsd` (hourly or daily; `AdId` dimension). Plays, **CPP**, attributed earnings and ROAS are **only in Ads Manager** (§3). <!-- temporal: 2026-11 -->
- Own CPP (spend ÷ new joins) disagrees with Ads Manager -> Ads Manager divides spend by **attributed** plays only, and plays/earnings lag **up to 48 h**. Compare creatives per asset in Ads Manager after 48 h and after `LEARNING` ends, over the same dates (§3).
- "Make an ad video" -> ad creatives are 16:9 **images** (up to 10, evenly distributed; others auto-resized). A sponsored tile can show the game's own **preview video** instead, if the billing account allows it; you can't upload a campaign video. The trailer goes in Creator Dashboard > Configurations > Places > a place > **Videos** (reviewed; shown first on the detail page, can show on Home; 3 uploads/month, rejections count) (§3, §4).
- Home thumbnails "don't change anything" -> Home thumbnails are a **separate pool** (Home Page tab / Thumbnail Personalization API), not the detail-page images. Needs 2-5 active; judge each by **Qualified Play Through Rate**; personalization shifts impressions to each segment's winner by itself (§4).
- No Home impressions at all -> default thumbnail only (custom one required), **Exclude from recommendations** on (Home metrics read zero), or a reduced-exposure banner in the Creator Dashboard (§1).
- Impressions fell, game unchanged -> weekly/holiday seasonality, competitors improving, or Roblox exploring less-matched cohorts. A weak start carries no penalty: signals use a moving window (§1).
- A/B "winner" on day 2 -> Roblox Experiments run 14-60 days and are locked once started; read the full window. Experiment metrics are **cumulative** per player, dashboards **daily**: numbers won't match (§5).
- Tuning change never reached players -> a live Config key with the same name wins over the code default (`GetValue("x") or DEFAULT`). Diff live keys against code after each release (§5).
- Targeted experiment players "drop out" -> experiments started after **2026-11-17** treat targeting as an entry check (enrolled players stay); older ones re-check per session (§5).
- "Is my D1 / session time / PTR good?" -> Analytics Overview **benchmark scorecards**: similar-player games (else genre, else all), shown as the **P50-P90 band**, daily; overlay in Explore. Needs **100+ DAU**; below that there is no official benchmark, so compare against your own past builds. Benchmarks are not a ranking signal.
- New players land alone in a small game -> **Server Fill** (place settings) reserving social slots: with max 6 and most slots held for friends, a 1-player server reads full to strangers (field case: 93% solo at 5-7 CCU). Use the default or **Maximum** fill, or reserve fewer; change only that, then measure.

## Limits

| Thing | Value (2026-11) |
|---|---|
| Kids & Select gate | 100 highly engaged age-checked plays / 60 days |
| Publishing fee / expedited review | 1,000 R$ / 50,000 R$ (48 h review, restarts on resubmit) |
| First-play bounce buckets | < 60 s and 61-180 s (negative signal) |
| Playtime signal cap | 60 min per user, per game, per day |
| Experiments | 14-60 days; control + up to 2 variants (matchmaking: up to 3) |
| Ad creatives | up to 10 images per campaign, 16:9 (1920×1080 ideal); plays/earnings lag up to 48 h |
| Ad attribution | new users 30 days; resurrected (7+ days away) 7 days; recent (< 7 days) that session only |
| Home thumbnails | 2-5 active (API: up to 5), 1920×1080, < 3 MB |
| Events | 10 ongoing/upcoming; Trending: started ≤ 7 days ago + 1,000 RSVPs |
| Update announcement | 60 chars, once every 3 days |

## 1. Home recommendations (official)

- Two stages: **retrieval** needs only a very low number of plays from any source (why old games can regrow); **ranking** uses only RFY-acquired users. PTR and bounce count those users' **first session** only; D2-7 and D8-28 keep following them even via Continue.
- Most important signals: play through rate, first-play bounce, play days per user (D1, D2-7, D8-28), playtime per user. Next: intentional co-play days, qualified play sessions, spend days, Robux spent. Per-user averages, so small games aren't disadvantaged. D-windows count separately and combined; a strong D8-28 with weak D1/D2-7 is unlikely.
- Diagnose a drop: Analytics > Acquisition > **Home Recommendations**; check the first group of signals, then the second.
- Misleading metadata (title/thumbnail promising content the game lacks) and near-copies of existing games get reduced exposure; the Creator Dashboard banner updates daily. Appeal via Support > Discovery Content Quality.

## 2. Audience gate and fees (official, 2026-11)

<!-- temporal: 2026-11 -->
- All-ages publishing needs good standing, verification, 2FA, a content rating (Kids: Minimal/Mild; Select adds Moderate) and **either** a Roblox Plus/Premium subscription held 2 consecutive months **or** a refundable fee. The subscription is checked only at publish/update time.
- Highly engaged player: account tenure, playtime in your game, and a purchase **anywhere on Roblox** in the last 60 days plus time in your game in that window. No spend in your game needed; criteria "will evolve".
- Ads Manager objective **Qualify for Kids and Select** targets these players, costs more per play, stops at the threshold; give it its own budget.
- Fee refunds, docs disagree: publish page says the 1,000 R$ fee refunds after **25** highly engaged players for 60 days without moderation; Kids & Select FAQ says auto-refund **90 days after eligibility** (or after payment if never eligible). Expedited fee: withdrawable after 90 days in good standing with 25. No refund after permanent moderation. Quote both.

## 3. Ads (official unless marked)

<!-- temporal: 2026-11 -->
- Placement: Home and search. A sponsored tile and the RFY tile can both show to one user. Games resembling existing games (metadata and place files) aren't prioritized; campaigns may not work.
- Reporting: when All Users looks weak, check the Recent Users and Resurrected Users views.
- Campaigns can be created and read through the Ads API (Open Cloud) or the Studio MCP without an API key (scopes `ad.campaign:read`/`write`). Cost per click is only a proxy: `ENGAGEMENT`/`ROBUX_SPEND` objectives optimize after the click.
- Field reports: ad players are cold traffic (lower playtime and D1 than Home); spend sets speed, not ceiling. Until the gate clears, all-ages targeting wastes impressions on players who can't join. Delivery can shift the audience within an hour at the same spend, so compare builds within one CTR band. Community CTR "benchmarks" are folklore; compare your own creatives.

## 4. Thumbnails, icon, title (official unless marked)

- Home personalization: activate 2-5 accurate thumbnails; it explores, then gives each segment's winner more impressions while keeping some exploration. Stats show after a few hours: impressions, qualified plays, avg session time, **QPTR = qualified plays ÷ Home recommendation impressions**, winner. Keep several active; don't crown one.
- Test new thumbnails with a major update, then leave them until the next update. Creator Hub's Home Page tab also shows a wait-about-7-days-between-tests note (owner-observed, 2026-11, not in the docs).
- API: a new configuration deactivates the old one and **resets statistics**; updating the active one keeps them. `homepageThumbnailIds` are homepage thumbnail IDs, not image asset IDs.
- Keep essential text off the thumbnail's bottom edge (player count covers it).
- Detail-page video must be authentic gameplay. Xbox, PlayStation and VR don't show video thumbnails.
- Field reports: search every candidate title (an exact match of a big game sits under it and reads as a clone); a higher click rate with worse bounce is a loss.

## 5. Experiments and live config

- Load the Studio MCP's `rbx-configs-experimentation` skill for ConfigService, flags and A/B setup, and `rbx-instrument-analytics` for events; settings, products and passes go through `open_cloud_invoke` (`roblox-studio-mcp` §2).
- `ConfigService:GetConfigForPlayerAsync(player)` (not `GetConfigAsync`, which skips targeting); call `GetValue` as late as possible, since it enrolls the player. One active experiment per config key.
- Rollout % excludes players first; 50/50 inside a 40% rollout tests only 20%/20%. Prefer one variant and one control on a large rollout.
- Making a decision promotes the variant to the default config; in-game experiments auto-complete 14 days after the decision date.
- Low traffic: use the dashboard's minimum detectable effect; skip tests whose MDE exceeds any change you'd act on, and ship one change per build instead.

## 6. LiveOps (official unless marked)

- Four update types: content cadence, major updates, quality of life, bug fixes. Cadence releases: art-led, under 3 weeks of effort, every 2-4 weeks, not instantly consumable (progression, limited-time, season pass).
- Season pass: about one month, at least a week's rest between seasons, about ten tiers, auto-enroll, visible Season UI, worthwhile final reward.
- Events: give each its own thumbnail; joins carry the event ID in `GameJoinContext`. Off-Platform Featuring: submit ≥ 7 days before start. Notifications reach opted-in 13+ users; call `ExperienceNotificationService:CanPromptOptInAsync()` in a `pcall` before `PromptOptIn()`.
