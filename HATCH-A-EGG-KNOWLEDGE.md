# HATCH A EGG: everything Claude must know (put this file at C:\Users\dirkv\CLAUDE.md)

Evidence tags: [Verified] read in a source snippet; [Third-party] fan/blog claim; [Convention] general practice, not from a listed video. No YouTube video transcript was read. Details: skills/roblox-game-design/references/sources.md

## 0. Working rules (strict)
- Develop ONE phase at a time. Before a phase: inspect existing systems, explain the plan, list files to change, WAIT for approval. After a phase: summarize, list created/modified files, explain how to test, list open issues, STOP.
- Do not rebuild working systems. Do not change the map unless the current phase says so. Small changes, one at a time.
- Ask the user to save (Ctrl+S) / keep a copy before risky changes. Prefer changes that are easy to undo.
- Never claim something works without testing it in Studio (Play) and saying what was tested.
- Answer in Dutch when the user writes Dutch. Keep answers short.
- Token budget is limited: read only what is needed, `/clear` between tasks.

## 1. The game
Roblox simulator "HATCH A EGG": buy eggs, hatch them in incubators, collect creatures, creatures earn cash, buy better eggs/incubators, expand base, unlock rarer creatures. Stealing is NOT core (maybe optional later).
Loop: earn cash -> buy egg -> incubate -> hatch -> place creature -> creature earns cash -> upgrade.
Current state (from screenshot): Incubator Shop in the middle, several bases with Slot 1-8, a Basic Incubator in slot 1, HUD buttons SHOP / INDEX / MY BASE and EGGS / CASH displays. HUD buttons are ~25% too big. Bases need to look cooler. Egg Shop with stock (and later a conveyor) is missing.
Incubators (initial, balance later): Basic $500 1 egg 60s; Speed $5,000 1 egg 40s; Double $25,000 2 eggs 60s; Golden $100,000 1 egg 20s; Rainbow $500,000 3 eggs 35s; Cosmic $2,500,000 4 eggs 20s. Everyone starts with a Basic Incubator.
Rarities: Common, Uncommon, Rare, Epic, Legendary, Mythical, Secret. ~20 creatures at start, each with name, model, icon, rarity, cash/second.
Roadmap: 0 inspect, 1 map, 2 egg shop, 3 conveyor, 4 incubators, 5 creatures, 6 money, 7 GUI, 8 mutations/evolution, 9 multiplayer/trading, 10 events/polish, 11 release. Current order the user asked for: smaller HUD buttons, better bases, Egg Shop with stock, conveyor later.

## 2. Architecture (Luau) [Convention]
- ModuleScripts for logic, thin Scripts to start them. Server code in ServerScriptService, shared data/config in ReplicatedStorage, client UI in StarterGui/StarterPlayerScripts.
- Data-driven config: one table per domain (Eggs, Creatures, Incubators) in a ModuleScript; adding an egg/creature = adding a table entry, no code change.
- Layout suggestion: ReplicatedStorage/Config/{Eggs,Creatures,Incubators,Rarities}, ServerScriptService/Services/{DataService,EconomyService,EggService,IncubatorService,BaseService,StockService}, Remotes folder in ReplicatedStorage.
- Use `--!strict` and type annotations where practical. One service = one responsibility. No global `_G`.
- Use CollectionService tags for slots/incubators/shops rather than hardcoded names. Use Attributes for small replicated values.
- Name things clearly; keep existing names where they already work.

## 3. Server authority and security [Convention]
- The server owns: cash, eggs, creatures, incubators, hatch timers, stock, random rolls. The client only requests and displays.
- Every RemoteEvent/RemoteFunction handler: check argument types and ranges, check the player owns the base/incubator/slot, check price/stock/capacity on the server, rate-limit per player, never trust a price or result sent by the client.
- Do rolls on the server with `Random.new()`; never roll on the client.
- Purchases must be atomic: check cash, deduct, grant, in one server function, no yields in between that allow double-spend. Guard against double-clicks with a per-player debounce/lock.
- Prevent duplication: when moving items (inventory <-> incubator <-> base), remove from source before adding to destination; trading (later) needs a server-side two-step confirm and an escrow table.
- Do not store authoritative state in Instances players can modify (client-owned objects, leaderstat values set by the client).

## 4. Saving data (DataStoreService) [Convention]
- Save: cash, eggs, creatures, incubator ownership, hatch progress, base upgrades.
- Wrap all DataStore calls in `pcall` with retry/backoff; use `UpdateAsync`; keep a per-player session lock or use a proven wrapper (ProfileStore/ProfileService) instead of hand-rolling.
- Autosave every 60-120 s, save on `PlayerRemoving`, and in `game:BindToClose` for server shutdown. Do not let a failed load overwrite good data (kick or retry; never save default data over a failed load).
- Version the save table (`version = 1`) so future updates can migrate.
- Hatch progress: store the ABSOLUTE end time (`os.time()` + duration) and the egg id, not a remaining-seconds counter. On load, compute remaining time; eggs finished while away are ready to hatch. Clients render the countdown from the end time.

## 5. Systems (how to build them) [Convention]
- Income: ONE server loop per server (e.g. every 1 s) that adds each player's total cash/second (sum of placed creatures x mutation multipliers). Do not run a loop or script per creature.
- Incubators: state machine per slot: empty -> incubating(endTime, eggId) -> ready -> hatched. Server decides the result at hatch time (or at placement, stored); client only animates.
- Weighted random: build one weighted table per egg; the same table feeds the odds UI (see section 7).
- Stock shop: shared server stock; restock on fixed time slots computed from `os.time()` so every server and every rejoin agrees; per-egg max stock and weight so rare eggs appear less; server-validated buy that decrements stock atomically; UI shows a timer to the next restock.
- Conveyor (later): server decides which egg spawns and its price; client moves visuals (tweens) only; buying is a server request with an egg id token; eggs removed server-side when bought.
- Creature placement: slots are tagged; one creature per slot; server validates ownership.

## 6. Performance and mobile [Convention]
- Keep part counts low; anchor static parts; avoid per-frame loops (use events, tweens, one central heartbeat for visuals); `StreamingEnabled` for bigger maps; reuse/pool visual effects; keep particle counts modest.
- Test on the Studio device emulator (phone and tablet) and with several local players.

## 7. Random items policy (egg game: IMPORTANT) [Verified, search of Roblox's Creator Hub page; re-read the page before shipping]
- Applies when random items are bought with Robux directly OR with in-game currency bought with Robux.
- Show all possible outcomes and the actual numerical odds BEFORE purchase. "Odds for each item below: X%" is allowed when items share odds.
- Luck boosts and pity systems must be explained and the displayed odds must update dynamically while active.
- Creators can restrict per user (`ArePaidRandomItemsRestricted`); ineligible users must not trade outcomes.
- Build the odds panel from the same table the server rolls on, so shown odds and real odds cannot drift.

## 8. UI [Verified, search + Convention]
- Style: bright saturated colors (#39F000 green, #00DFFF cyan, #FFE600 yellow, #00E900 money green, #FFFFFF, #111111), thick black outlines, rounded buttons, bold white text with black stroke, simple layouts, large readable text. Same style in every menu.
- [Verified] Mobile first, Scale not Offset, keep important buttons out of the default mobile control zones (bottom-left, bottom-right), follow Roblox adaptive design guidelines. Use `UISizeConstraint`/`UITextSizeConstraint`, `UIAspectRatioConstraint`, `UIScale`; check positions per device.
- HUD buttons should be roughly 25% smaller than now. Buy buttons show price and a greyed-out "need $X" state.
- Test phone, tablet and PC views before calling UI done.

## 9. Design knowledge (condensed from skills/roblox-game-design/SKILL.md)
- [Verified] Core loop = minute-to-minute interaction + most repeated actions + progression engine. Fill the 60 s hatch wait with visible progress, income ticks, stock timer, quests.
- [Verified] Roblox discovery weighs retention across D1, D2-7, D8-28; docs say focus first on D1 and average session time. Median across Roblox games (GameAnalytics 2026): D1 10.3%, D7 1.6%, D30 0.5%. Genre sites quote higher simulator numbers but disagree: compare with your own Creator Analytics.
- [Verified] Onboarding: brief tutorial or tooltips, not a long walkthrough; judge by D1 and the player funnel. Log each tutorial step. First egg within ~5 minutes.
- D7 hooks [Convention]: daily rewards, quests, Index (collection goal), rotating/limited eggs. D28: rebirth, mutations, new worlds, events.
- Fun [Verified + Convention]: make the hatch the show (anticipation, bigger reveal for rarer creatures); do not reward every tiny action; creatures visible and moving in the base; show odds; consider pity.
- Stock shop [Third-party]: Grow a Garden restocks seeds about every 5 min and eggs about every 30 min with a global timer; rare items sell out fast. Retention effect is an inference, not measured.
- Monetization [Third-party, verify in Creator Hub]: sell convenience/cosmetics (2x cash, extra slots, luck, skins, starter pack), not required progression; passes (permanent) vs developer products (repeatable, need `ProcessReceipt`); cross-experience sales ended around end of May 2026. Add monetization only after the free loop works.

## 10. Working with Roblox Studio through MCP
- Server name in Claude Code: `Roblox_Studio` (check with `/mcp`). Studio must be open with the MCP switch on (Assistant settings > MCP servers).
- Inspect before changing: list Workspace/ServerScriptService/StarterGui contents and read existing scripts first.
- Make small, reversible edits; name new objects clearly; put new scripts in the folders from section 2.
- After a change, tell the user exactly how to test (Play, what to click, what to expect), and mention if anything could not be tested.
- If a tool call fails, say so plainly; do not pretend it worked. Hook errors ("hook failed") shown in the terminal are warnings from the user's setup, not Studio errors.

## 11. Known gaps
- No video transcripts were read (YouTube was unreachable). No developer postmortem for Grow a Garden. No sources found yet on reveal-animation design or idle-game offline progression beyond the 2015 GDC idle-games talk.
