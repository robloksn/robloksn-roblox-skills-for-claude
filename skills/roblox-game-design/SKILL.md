---
name: roblox-game-design
description: Game-design guidance for Roblox simulators and collection games (core loops, retention, onboarding, UI, monetization, fun). Use when planning or reviewing features, progression, shops, UI or monetization for HATCH A EGG or similar Roblox games, before writing code for them.
---

# Roblox Game Design (HATCH A EGG)

Use this skill to decide WHAT to build and WHY, before the Luau work. Pair it with a Luau/security skill for the HOW.

## Evidence levels (read this first)
Every technique is tagged:
- **[Verified]** stated in a source that was actually read (search snippet or Roblox doc excerpt, see `references/sources.md`).
- **[Unverified]** reported by a search snippet or video title only; the video was NOT watched.
- **[Convention]** general simulator-design practice from model knowledge; NOT taken from the listed videos. Treat as a hypothesis and test it.

No video transcript was read when this skill was written (YouTube was unreachable). Do not cite this skill as "what the videos say".

## 1. Core loop
- **[Verified]** A core loop is the fundamental gameplay cycle that keeps players engaged and returning. Roblox's docs split it into minute-to-minute interaction, the most repeated actions, and a progression engine.
- **[Unverified]** Idle/simulator games retain players through a core loop plus a metagame loop (GDC "Idle Games" talk, see sources).
- HATCH A EGG loop: earn cash -> buy egg -> incubate -> hatch -> place creature -> creature earns cash -> buy better egg/incubator.
- Rule: every loop step must give a visible reward within seconds. Hatch timers (60s) are the slowest step, so fill the wait: income ticks, hatch-progress bar, stock timer, quest progress.
- Rule: a player should always see their next goal (next incubator price, next egg tier, next index entry).

## 2. Retention
- **[Verified]** Roblox discovery weighs retention across day 1, days 2-7 and days 8-28 (Roblox newsroom, June 2026). Design for D1, D7 and D28 separately.
- **[Verified]** Roblox docs recommend tracking D7 and D30 retention and Robux conversion.
- **[Unverified]** RDC 2025 "The Retention Playbook" (Jailbreak, Evade, Bee Swarm Simulator, Gunfight Arena creators).
- **[Verified, search]** Roblox ties D1 to the core loop, first-time experience and performance, and says to focus first on D1 and average session time. Creator Analytics compares you with similar experiences; Roblox says its benchmarks do not feed the Recommended-for-You algorithm.
- **[Verified, search]** Cross-game medians (GameAnalytics 2026 report): D1 10.3%, D7 1.6%, D30 0.5%; top 1% D1 22.2%, D30 4.7%. Use these as the defensible baseline.
- **[Conflicting]** Genre sites quote simulator D1 20-35%, D7 8-18%, D30 3-7%; they disagree with each other and with GameAnalytics. Do not set targets from them. Compare against your own Creator Analytics percentiles.
- Techniques for HATCH A EGG:
  - D1: first 5 minutes must hatch a first egg. Pre-fund new players so the first egg is affordable; Basic Incubator is already owned.
  - D7: **[Convention]** daily rewards, quests, a collection index (completion goal), limited-time/rotating eggs.
  - D28: **[Convention]** rebirth with permanent bonuses, mutations, new worlds, events.
  - Hatch progress persists offline (already in the brief); show an "while you were away" summary on return.

## 3. Onboarding (first 5 minutes)
- **[Verified, search]** Roblox defines FTUE as the opening minutes and judges it by Day-1 retention and onboarding goals (the "player funnel": how many players get through each step). Its guidance: a brief tutorial or contextual tooltips, not a long walkthrough, so players reach the fun fast; show unfamiliar controls on screen.
- **[Anecdotal]** One simulator developer reports players skip tutorials and that losing 60%+ in the first minute means a broken FTUE. One person's data, not a benchmark.
- **[Convention]** Log each tutorial step so you can see where players drop.
- **[Convention]** Guide with an arrow/beam to: Egg Shop -> buy egg -> base -> incubator -> wait -> hatch -> place creature -> see cash tick.
- One instruction on screen at a time; no walls of text.
- Do not show locked systems (trading, rebirth) to brand-new players; reveal them as progression milestones.

## 4. What makes it fun
- **[Convention]** Anticipation and reveal: the hatch must be the show. Shake, glow by rarity, sound, a big reveal, rarity banner. Rarer = longer, louder reveal.
- Collection goals: Index with silhouettes for undiscovered creatures.
- Visible growth: creatures walk around the base, base fills up, numbers climb.
- **[Verified, search]** "Game feel"/juice (GDC Europe 2012 "Juice It or Lose It") means abundant feedback (sound, particles, screen shake, animation) on interactions; sources note it makes interaction more pleasurable but does not replace mechanics, and rewarding every tiny action makes big rewards lose impact. Spend your juice on the hatch, not on every click.
- **[Verified, search]** Anticipation: a modest reward after a well-paced build can feel better than a big one with no ceremony. This supports the hatch timer + reveal.
- Fair randomness: show odds on the egg info panel (required in some cases, see section 6b); consider pity/guarantees so bad luck never feels hopeless.
- **[Verified, search]** Pity example in Roblox simulators: a counter that fills toward a guaranteed rare (e.g. 49/50 then reward). Layered RNG is common: roll rarity tier first, then a creature inside that tier. Known pitfall: displayed odds drifting from coded odds, so generate the UI from the same table the server rolls on.
- Social: visible bases and rare-creature announcements are cheap and effective; keep optional stealing out of the core loop.

## 5. UI
- **[Unverified]** Video titles on modern Roblox UI exist (React Luau; "make your UI look 10x better"); contents not checked.
- HATCH A EGG style (from the project brief): saturated colors, thick black outline, large rounded buttons, bold white text with black stroke.
- **[Verified, search]** Roblox guidance: design mobile first; think in Scale, not Offset; keep important info and buttons out of the default mobile control zones (bottom-left and bottom-right); follow the adaptive design guidelines (screen size, orientation, input type). Community tip: use `UISizeConstraint`/`UITextSizeConstraint` so elements don't become tiny on phones; `UIScale` scales around the anchor, so check positions per device. Consoles: 1.5x scale and TV-safe areas.
- Rules: scale-based sizing with `UIScale`/`UIAspectRatioConstraint`; buttons large enough for touch but not dominating the screen (current HUD buttons were judged too big: reduce ~25%); respect safe areas; one consistent component set (buttons, panels, popups); test on phone emulator before PC.
- Show cost and affordability on every buy button (grey out + "need $X").

## 6. Monetization
- **[Unverified]** Third-party video titles on Roblox monetization exist; contents not checked. Treat creator income claims as marketing.
- **[Third-party, several agree]** Around 29-30 May 2026 Roblox stopped cross-experience sales: a pass or product can only be sold inside the experience it belongs to. This explains the earlier "disabled" claim; passes and developer products still exist in-experience. Still verify in the current Creator Hub docs.
- **[Third-party]** Passes = permanent perks (one sale per player); developer products = repeatable consumables. Products need server-side receipt handling (`ProcessReceipt`), passes are an ownership lookup. Pricing advice is anecdotal (round numbers such as 99/199/299/499/999; conversion drops above ~500 Robux).
- **[Third-party]** Grow a Garden sells a paid restock (reported 79 Robux) next to a free 5-minute timer; fan guides, not a developer source.
- **[Convention]** Sell convenience and cosmetics, not required progression: 2x cash, more incubator slots, lucky-egg boosts, cosmetic incubator skins, starter pack. Avoid spammy popups; max one prompt per natural pause.
- Keep monetization out of Phases 0-6; add it after the free loop retains.

## 6b. Paid random items policy (IMPORTANT for an egg game)
**[Verified, search of Roblox's Creator Hub page, last updated 15 Oct 2026 per search metadata; re-read the official page before shipping]**
- Applies to random items bought with Robux directly OR with in-game currency that was bought with Robux. If players can buy cash/gems with Robux and spend it on eggs, eggs fall under this policy.
- You must show all possible outcomes and their actual numerical odds BEFORE the purchase. A single "Odds for each item below: X%" line is allowed when items share odds.
- Luck boosts, pity systems and rate-ups must be explained, and the displayed odds must update dynamically while they are active.
- Creators can restrict access per user (`ArePaidRandomItemsRestricted`); ineligible users must not be able to trade the outcome.
- Design consequence: generate the odds panel from the same weighted table the server rolls on, and decide early whether any Robux purchase can feed egg buying.

## 6c. Stock / restock shops
- **[Verified, search; fan guides]** Grow a Garden: seed/gear shops restock about every 5 minutes, egg shop about every 30 minutes; the timer is global (same for everyone), stock is limited, rare items sell out quickly, which creates scarcity and a reason to return. No developer postmortem or retention data was found, so the retention effect is an inference.
- A DevForum thread reverse-engineering the GaG stock system exists (not read).
- For HATCH A EGG: shared server stock with `os.time()`-based restock slots (deterministic, survives server restarts), per-egg weights so rare eggs appear less, always server-validated.

## 7. Applying to HATCH A EGG (priority order)
1. Fix HUD button sizes (small, safe).
2. Egg Shop with **stock + restock timer** (shared server stock), server-validated. Adds a retention reason to return.
3. Improve bases (name sign, theme, display area for creatures).
4. Hatch reveal polish (the "fun" moment) before adding more systems.
5. Index + daily reward (D7 hooks).
6. Conveyor for rotating/limited eggs (optional, after stock works).
7. Telemetry first: log D1/D7 events (purchase, hatch, session length) so decisions use data, not guesses.

## 8. Review checklist before approving a feature
- Does it make the core loop faster to understand or more rewarding?
- Which of D1 / D7 / D28 does it help?
- Can a new player ignore it safely?
- Is all money/egg logic server-authoritative and saved?
- Does it work on mobile?
