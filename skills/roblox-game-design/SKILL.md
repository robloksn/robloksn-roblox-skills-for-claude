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
- Techniques for HATCH A EGG:
  - D1: first 5 minutes must hatch a first egg. Pre-fund new players so the first egg is affordable; Basic Incubator is already owned.
  - D7: **[Convention]** daily rewards, quests, a collection index (completion goal), limited-time/rotating eggs.
  - D28: **[Convention]** rebirth with permanent bonuses, mutations, new worlds, events.
  - Hatch progress persists offline (already in the brief); show an "while you were away" summary on return.

## 3. Onboarding (first 5 minutes)
- **[Convention]** Guide with an arrow/beam to: Egg Shop -> buy egg -> base -> incubator -> wait -> hatch -> place creature -> see cash tick.
- One instruction on screen at a time; no walls of text.
- Do not show locked systems (trading, rebirth) to brand-new players; reveal them as progression milestones.

## 4. What makes it fun
- **[Convention]** Anticipation and reveal: the hatch must be the show. Shake, glow by rarity, sound, a big reveal, rarity banner. Rarer = longer, louder reveal.
- Collection goals: Index with silhouettes for undiscovered creatures.
- Visible growth: creatures walk around the base, base fills up, numbers climb.
- Fair randomness: show odds on the egg info panel; consider pity/guarantees so bad luck never feels hopeless.
- Social: visible bases and rare-creature announcements are cheap and effective; keep optional stealing out of the core loop.

## 5. UI
- **[Unverified]** Video titles on modern Roblox UI exist (React Luau; "make your UI look 10x better"); contents not checked.
- HATCH A EGG style (from the project brief): saturated colors, thick black outline, large rounded buttons, bold white text with black stroke.
- Rules: scale-based sizing with `UIScale`/`UIAspectRatioConstraint`; buttons large enough for touch but not dominating the screen (current HUD buttons were judged too big: reduce ~25%); respect safe areas; one consistent component set (buttons, panels, popups); test on phone emulator before PC.
- Show cost and affordability on every buy button (grey out + "need $X").

## 6. Monetization
- **[Unverified]** Third-party video titles on Roblox monetization exist; contents not checked. Treat creator income claims as marketing.
- **[Unverified, must check]** One third-party page claimed game passes/developer products were "disabled as of May 30, 2026". Roblox's own docs still described them. Verify in the current Creator Hub docs before building any monetization.
- **[Convention]** Sell convenience and cosmetics, not required progression: 2x cash, more incubator slots, lucky-egg boosts, cosmetic incubator skins, starter pack. Avoid spammy popups; max one prompt per natural pause.
- Keep monetization out of Phases 0-6; add it after the free loop retains.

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
