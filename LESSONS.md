# What I've learned about scripting on UO Outlands

Compiled 11 Dec 2026 from building and testing the farm-loop and dexxer scripts with Sir.
Updated 12 Dec 2026 with what the Outlands Razor source, the wiki and released scripts settle.
Each lesson says where it comes from:

- **[game]**: Sir ran it on Outlands and saw the result.
- **[doc]**: Razor CE guide, Outlands wiki or shard rules (linked).
- **[ref]**: a released script that Sir uses or shared (Jaseowns dexxer and recycle, Lord Glacier's Dexxer Auto Pilot).
- **[src]**: the public Outlands Razor source ([UOOutlands/Razor](https://github.com/UOOutlands/Razor), outlands branch, 1 May 2022). Older than Sir's client, so the game wins where they differ.
- **[guess]**: my own inference, not yet confirmed.

## 1. Rules of the shard

- Only the Outlands Launcher (ClassicUO plus Razor) may be used. "Any method of automation or
  programmatic data extraction from the game client is not allowed", and reacting to in-game
  events through scripts or bots is prohibited. [doc: [rules](https://uooutlands.com/?p=1609), updated 2 Aug 2026]
- Unattended skill training is allowed. Unattended gathering, codex XP or NPC farming is not:
  staff can act if you're unresponsive for 2 minutes. [doc: same]
- Rule 3.4: data shown by the client and Razor "must be acted upon manually by the player". Rule 12
  also names "unattended automation" as something staff act on. [doc: same, 2 Aug 2026]
- Sir's position: "Automated does not equate to unattended." The scripts are for attended play,
  started with a key press. The red-escape auto recall reacts to an in-game event, which is the
  grey zone of rule 3.3. Sir chose it knowingly.
- Staff on auto recall when a red shows up: no ruling found. The rules page, the wiki's Razor
  Scripting page and FAQ, and a 2024 Reddit thread about Razor limits say nothing about it beyond
  rule 3.3. [doc, searched 12 Dec 2026] Released scripts do it openly: Lord Glacier's Dexxer Auto
  Pilot, and Mushnar's Mostly Safe Mining v1.7 (Aug 2025, on Jaseowns' outlands.uorazorscripts.com),
  which recalls home when Tracking reports a hostile within 50 steps. [ref] That shows common
  practice, not staff approval. Only staff can answer.
- LootGoblin (an approved tool) doesn't loot. It reads maps and prices. [doc: [Loot Goblin](https://github.com/dust765/Loot-Goblin)]
- Looting can't be scripted. Outlands disables autoloot. Glacier's script says "aside from movement
  and looting (which cannot be scripted)". [ref]
- Walking was removed from scripts (Jaseowns mining header, 10 Jul 2023). Sir: assume no walking. [ref]
- In structured PvP (events, faction flagged), many commands stop working (getlabel, wait,
  settimer, findbuff and others). Player serials read as 0. [doc: [Razor Scripting](https://wiki.uooutlands.com/Razor_Scripting), edited 3 Dec 2026]
  The same page says "Non-consensual pvp (example PKing) is not affected", so a red attacking you
  doesn't switch those commands off and the red escape still runs. [doc]

## 2. Razor syntax that works on Outlands

- Comments: `//` or `#` at the start of a line. [doc: [comments](https://www.razorce.com/guide/comments/)]
  A `##` comment containing `;` and `->` gave "Unknown command (Line 5)", and removing them fixed
  it. [game] Cause, from the Razor source: the lexer splits every line on `;` before it checks for a
  comment, so the text after a `;` runs as its own command. Keep `;` out of every line, comments
  included. [src: UOOutlands/Razor, Razor/Scripts/Engine/Lexer.cs, `Split(';')` then
  `StartsWith("//")`, master and outlands branches]
  The text after the `;` runs as a command even mid-script, so the error shows when the script
  reaches that line. Seven comment lines in other scripts had a `;` (cure-self, travel-home,
  travel-next-spot, red-escape-block, quick-escape-gate, recycle-while-farming, tracking-on).
  All fixed 12 Dec. A `;` at the very end of a line is harmless, because the empty part is skipped. [src]
- Commands are case sensitive (`Dress` is unknown, `dress` works). [src: Interpreter.cs, Dictionary lookup]
- Source caveat: the public UOOutlands/Razor source is from 2022 (outlands branch, 1 May 2022). Its
  `findtype` has no `|` list, yet Glacier's `|` lists work in game, so the client Sir runs is newer.
  Trust the game over that source where they differ. [src][ref]
- Variables: `varexist keeperbag` with no quotes. `if not varexist x` + `overhead 'Target your x'` +
  `setvar x` asks for a target once and remembers it across runs. [game]
- `findtype` takes an item name, a graphic ID, or several joined with `|`, and names and IDs can
  be mixed (`"iron ingot%s|board%s|3972"`). Then a source (`backpack`, `self`, `ground`, a
  container variable), a hue, and `as name`. [doc + ref]
  - The name is the item's base art name, not its hover text: heal potions are
    `"Yellow Potion"` and bandages `"clean bandage%s%"`, where `%s%` marks the plural. [ref]
    Confirmed: Razor compares the name with the art's name in the client's data files, whole
    and ignoring case (`ItemData.Name.Equals(name, OrdinalIgnoreCase)`). [src: World.cs]
    "skinning map" matched in game, so Outlands' own art data names that map that way.
  - Exact full names work (`"skinning map"`), and a shorter name doesn't match a longer one
    (`"resource map"` missed the skinning map). [game] There is no wildcard, so you can't say
    "everything in my backpack". [doc]
  - If a name doesn't match, use the graphic ID.
- Moving a stack: `lift item 9999` then `drop container -1 -1 -1`, `wait 650`, `@ignore item`,
  and `@clearignore` after the loop. [game]
- Furniture by name on the ground works: `findtype "repair bench" ground -1 -1 3 as bench`. [game]
- Context menus: `menu serial N`, then `wft 500` and `target self` where the menu asks for a
  target (vault = menu 0, then target self). [game]
- Gump buttons: `waitforgump any 5000`, `gumpresponse N`, `gumpclose`. Buttons pressed too fast
  get lost: wait 1 to 1.5 s between them, and re-check the result instead of trusting the
  script's own message. [game]
- `getlabel item var` then `if "0 items" in var` reads a container's item count. [game]
  How it works: getlabel single-clicks the item, collects every label line, and puts a space
  before each one. It waits up to 2 s for the first line, then 0.5 s for more. [src: Outlands.cs]
  So `" 0 items"` (with the space) tells 0 items apart from 10, 20 or 100. [src + game]
- `in` is case sensitive (`"0 Items"` would not match `"0 items"`). Quoted text keeps its leading
  spaces. `and` / `or` can join several `in` checks on one `if` line. [src: Interpreter.cs, TextParser.cs, Lexer.cs]
- `counttype (name or graphic) [source] [hue] [range]` returns how many of an item you have
  (stack amounts added up). [src: Outlands.cs]
- Every command the repo's scripts use is in the Outlands Razor source, except `cooldown`, which
  is newer and works in game (dexxer, and the wiki's PvP list names it). [src + game]
- `say '[RecallCharge HOA GH'` recalls by rune name from a charged runebook. [game]
- Razor's "Set Grab Item Hotbag" doesn't catch items taken with ClassicUO's Gridloot. [game]
- Organizer agents work (`hotkey "Organizer Agent-01"`, then `while queued / wait 100 / endwhile`),
  but each item type must be added by hand once. Sir found that too much setup. [ref]
- A `waitforgump id 5000` in the main loop can freeze a combat script for 5 s whenever that gump
  is closed. Use short waits and a timer. [game]

## 3. Outlands game facts the scripts rely on

- **Guild house tile:** repair bench (double-click), Magic Item Vault (menu 0, target self, takes
  only repaired, identified, undyed magic gear), Bank Deposit Safe (menu 0: gold, checks,
  doubloons), storage shelf (menu 0 restock, menu 1 resupply). [game + doc]
- **Distribution Chest:** button 1 three times sends everything (with "Always Send Items to Bank"
  on). It won't send trapped containers. Button 10 empties nested containers and button 11
  returns empty containers. The guild has three chests, so the script asks which one. [game + [doc](https://wiki.uooutlands.com/Distribution_Chest)]
- **Pouches:** `[pouch` pops a random trapped pouch, and Sir's nested keeper pouch can be the one.
  Keepers stay inside when it pops. [game]
- **Chivalry:** Holy Light costs 5 symbols and heals self plus party, and also deals 100 × chiv%
  damage to 5 enemies. Divine Fury costs 4 (+15% swing speed, 30 s), Enemy of One 3 (+20% melee
  damage, 30 s), Consecrate Weapon 2. Each has a 30 s cooldown. Symbols regenerate at 1 per 5 s,
  up to chiv/10. [doc]
- **Healing:** a self bandage takes 10 to 15 s (10 s at 100 Dex). Damage causes slips but
  doesn't cancel it. It cures poison at 60+ Healing and Anatomy. [doc]
- **Greater Heal potion:** 10 s cooldown, heals 50% × Alchemy/100 (base 20 to 40). Greater Cure
  and Total Refresh have no cooldown, and Greater Explosion has 15 s. Greater Strength and Greater
  Agility have a 2 minute cooldown. The Potion Codex and Bandolier take 0.75 / 2.25 / 3.75 s off
  potion cooldowns. [doc: [Alchemy](https://wiki.uooutlands.com/Alchemy)]
- **Recall:** 2.00 s to cast (other 4th circle spells take 1.25 s). The travel scripts wait 5 s,
  which covers it with room for lag. [doc: [Spell Circles](https://wiki.uooutlands.com/Template:SpellCircles)]
- **Weapon abilities:** 3 per weapon, sharing one meter (60 s, down to 24 s). For Dual Wielding:
  - **Bladewhirl:** hits up to 4 other targets within 4 tiles for 100% weapon damage.
  - **Knightly:** +20% accuracy and melee damage in the enemy's front arc for 15 s, and raises aggro.
  - **Knave:** +35% melee damage from the enemy's side or rear arc for 15 s, and lowers aggro.
  [doc: [Dual Wielding codex](https://wiki.uooutlands.com/Template:DualWieldingCodex)]
- **Resource maps:** Ore Map, Lumber Map, Fishing Map, Skinning Map, each with a material tier. [doc: [Resource Maps](https://wiki.uooutlands.com/Resource_Maps)]

## 4. How Sir wants to work

- Start small, never guess, and name the source.
- Send one short message, the full script to paste over (never "change these lines"), and one
  test at a time.
- Scripts sort loot themselves. Don't ask Sir to hand-sort before a run.
- Weapons and armor go to the vault, loot goes to the bank through the Distribution Chest, gold
  goes to the safe. Reagents and spell scrolls aren't kept.

## 5. Mistakes I made, so I don't repeat them

- I took "loot" to mean the keepers. Next time, ask what a word means before building on it.
- I trusted a script's "Loot sent" message without checking. Now the script re-reads the chest first.
- I listed category names from the wiki ("resource map") as if they were item names.
- I built a loot-bag design before checking how Sir loots (Gridloot fills the backpack).
- I put a `;` in a comment and broke the dexxer.

## 6. Where each script stands

| Script | State |
| --- | --- |
| travel-home | Works in game |
| drop-off (repair, vault, safe, restock) | Works in game |
| distro-loot | Works in game. Everything Sir had was sent, the skinning map included. 12 Dec: empty-chest check tightened, not tested yet |
| recycle-while-farming | Sir's Jaseowns script with Sir's keep levels, in use |
| dexxer 1.4.13 | 1.4.12 worked in game (better survival, stays on target, a bit snappier). 1.4.13 uses Knightly instead of Knave (Sir's choice, 11 Dec), not tested yet |
| travel-next-spot | Not tested: farm runes farm1 to farm3 not set up yet |
| red-escape-block, quick-escape-gate | Not tested. 12 Dec: red escape now recalls to HOA GH (it still said home) |

## 7. Gaps

### Filled now, without Sir
1. Comment syntax: `//` or `#`, at the start of the line. [doc]
2. How `findtype` names work: base art name, exact, `%s%` plurals, `|` lists. [ref + game]
3. Heal potion cooldown: 10 s. The dexxer's potion timer can be checked against it.
4. What Knave really does: its bonus only counts from the enemy's side or back, and it lowers
   aggro. Solo, the monster usually faces you, so Knightly (front arc, +20%) likely fits solo
   better. [doc + guess] Sir switched to Knightly in 1.4.13 (11 Dec). Whether the monster really
   faces you is still a guess. If Knightly isn't unlocked, the script stops using abilities.
5. Resource map names: Ore, Lumber, Fishing and Skinning Map. Only "skinning map" is tested.
6. Distribution Chest limits: no item limit stated, trapped containers never sent.
7. LootGoblin doesn't loot, so looting stays manual.

8. Why the `;` broke a comment line: Razor splits each line on `;` before it checks for a comment. [src]
9. How `findtype` names match: the art's name in the client data, whole, any case. [src]
10. The recall wait: Recall casts in 2 s, so 5 s is enough. [doc]
11. distro-loot's empty-chest gap: getlabel spaces out label lines, so `" 0 items"` fixes it. [src]
12. Staff and auto recall: no written ruling exists in the rules, wiki or FAQ. [doc]

### Still open, only Sir or the game can answer
1. Which dexxer action still feels late: bandage, Chivalry spells or attacks.
2. Farm runes farm1 to farm3 and the `weapons` Dress list, then a test of travel-next-spot.
3. Red escape and the dungeon gate escape, tested in a safe spot.
4. Whether staff consider auto recall on reds within rule 3.3. Only staff can answer this.
5. Whether Knightly is unlocked on Sir's Dual Wielding codex.
6. The exact label of Sir's Distribution Chest. The new `" 0 items"` check assumes a space or a
   bracket before the 0. If distro-loot now says "Chest is not empty" at an empty chest, the label
   is laid out another way.

### Still open, no source settles it
1. The base art names of rares that Sir hasn't looted yet (cards, lanterns, cloth). The 25 names
   in distro-loot are a best try. Razor matches the art's name in Outlands' own data files, which
   aren't public, so only the game can settle them. Any that stays behind needs its exact name or
   graphic ID. Typing `>item` in chat and targeting the item makes Razor print both, with its hue. [src: Core/Commands.cs, `>` prefix on non-OSI shards]
