# What I've learned about scripting on UO Outlands

Compiled 11 Dec 2026 from building and testing the farm-loop and dexxer scripts with Sir.
Updated 12 Dec 2026 with what the Outlands Razor source, the wiki and released scripts settle.
Second pass 12 Dec 2026: a wide study of released scripts, with no tests asked of Sir.
Third pass 31 Dec 2026: taming and barding, and how fast a script can run, from the tribard tamer script.
Each lesson says where it comes from:

- **[game]**: Sir ran it on Outlands and saw the result.
- **[doc]**: Razor CE guide, Outlands wiki or shard rules (linked).
- **[ref]**: a released script that Sir uses or shared (Jaseowns dexxer and recycle, Lord Glacier's Dexxer Auto Pilot),
  or one of the ~1,150 scripts on [outlands.uorazorscripts.com](https://outlands.uorazorscripts.com/) (read from Jaseowns'
  backup of the site, 10 Dec 2026), named by title and author.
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
- `findtype ... backpack` also looks inside every bag in the backpack, as deep as they go. The last
  number limits the depth: `findtype X backpack any any 1` finds only loose items. [src:
  CommandHelper.cs, CheckInContainer, depth 100 by default] Twelve released scripts use it, among
  them dennozz's SUPER ID-Recycler-while-farming. [ref] The loot scripts now use it, so nothing is
  taken out of Sir's keeper pouches.
- Lists and timers stay until Razor closes, across script runs (one shared table). [src: Interpreter.cs]
- `for 5` ... `break` ... `endfor` repeats a block. Glacier uses it for recall retries. [src + ref]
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

- A variable made with "as" inside an if is gone after its endif. To use it later, copy it with @setvar! in the same block. [src, seen in the 2022 engine]

### How fast a script runs
- Razor runs one statement per 25 ms tick. An `if` that is false still costs two ticks (`if` and
  `endif`). One long `if/elseif` chain costs two ticks in all when nothing applies, so a main loop
  is best built from a few chains, most urgent first. [src]
- `getlabel` is the slow one: it waits for the server's answer (up to 2 s), then a further 0.5 s
  for more lines. On a human-bodied creature it never gets an answer, and `find` skips those. Read
  labels only when the answer is needed, never on every pass. [src]
- `hotkey "Target Closest/Next ..."` works inside the client and sets the last target at once, so it
  needs no wait for the server after it. [src]
- `and` / `or` are read strictly left to right, with no precedence, and every part is evaluated.
  `A and B or C` means `(A and B) or C`. [src]
- `<` and `>` with a variable on the left compare text, not numbers. Put the number expression
  (`timer`, `diffhits`, `counttype`, `list`) on the left. [src]
- `insysmsg` removes the message it finds, so the order of checks matters. [src]
- `break` / `continue` inside an `if` leave a scope open. A flag in the `while` line is safer. [src]
- Lists, timers and `@setvar!` variables live until Razor closes. Set up state once, behind a
  `timerexists` check, if another script can restart this one. [src]
- `bandaging`, `casting` and `cooldown` are newer than the 2022 source, but released scripts use them. [ref]
- A long loop is the danger: every false `if` costs two ticks, so a flat script of 200 `if`s needs seconds per round. Put rare
  work behind one outer `if` with a timer, and repeat the health part before and between the slow bard skills. In the bard dexxer
  that brought the wait for the next health check to a median 0.6 s. [src + engine test, not game]

- "If with no matching endif (Line: 1)" means the scan for the `endif` ran off the end of the script, so look at the end and
  not at line 1. Most often the copy in Razor is cut short. Cutting the bard dexxer 1.0 at about 50,000 characters gives
  exactly this message, and only once a fight starts. [src + engine test]
- Razor has no size limit that matters here: Glacier's released script is 1.2 MB. The 48 KB rule I kept for a day was wrong. Long scripts
  can get cut off when they are copied out of the app, so give Sir the file to download, and say in its header how many lines it has. [guess: why 1.0 was cut]
- The setup above the main loop costs a tick per line too. The all-in-one script needs about 9 s for its first start and 5 s for a restart (bard key,
  death). Timers and remembered values go behind one `if not timerexists`, so a restart skips them. [src + engine, not game]
- Put a check that matters (health, closest monster) between all long steps as one `if/elseif` chain that does one thing. It costs two ticks when nothing
  is due. A nested block costs ten as soon as the outer `if` is true, which in a fight is nearly always. [src + engine, not game]
- What makes a script slow is the steps per loop, not its size. Everything for an absent skill behind one `if` costs two ticks. What cut the time
  from a hit to the first heal most, in the engine: a health check between all long parts (two ticks each when healthy), drinking a heal
  potion without reading its label when the last one was 10 s ago, and remembering names already read. [src + engine, not game]
- Never block on the server in a script that keeps someone alive. Use an open skill or order as a state
  ("waiting for the cursor", "waiting for the answer") and look at it once per pass, with health first.
  Version 2.0 of the tribard tamer waited up to several seconds per bard skill, and Sir died with it. [game + src]
- Count a potion as used only once one is gone from the pack, or "potion satchel used" shows. Starting a
  10 s timer on the click alone locks healing when the server refuses the click. [ref: Glacier, Jaseowns]
- "You must wait" also matches the item delay message. For skills, look for "use another skill". [ref]
- Hotkeys "Target Closest ..." look 12 tiles far. "Next ..." looks as far as the client sees (18), so
  only "Next" finds far monsters. Both skip human bodies when they say "Monster". [src]
- Numbers in variables compare as text with `<` and `>=`: "10" is less than "9". Use `=` for codes. [src]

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
- **Recall:** 2.00 s to cast (other 4th circle spells take 1.25 s). [doc: [Spell Circles](https://wiki.uooutlands.com/Template:SpellCircles)]
  Released scripts wait 2.5 s after `[RecallCharge`. A hit can break the cast with "Your
  concentration is disturbed". Glacier's Dexxer Auto Pilot 4.0.2 (Nov 2026) checks for that and
  recalls again, up to 5 times. travel-home, travel-next-spot and the red escape now do the same,
  then wait 2.5 s more before re-equipping. [ref]
- **Item art names** (what `findtype` by name matches), from nev0r's "Item names and serials" list:
  most rares have plain art names, like "flask" (Aspect Distillation), "bottle" (dyes, Aspect
  Extract), "map" (treasure map), "Book of Truth" (mastercrafting diagram), "chain link",
  "void orb", "scroll of calling", "folded cloth", "parchment" (collectable card). So the old
  rare lines that searched by names like "aspect core" never matched. Rares now go by type ID. [ref]
- **Arcane scrolls** share type 3827 and the name "blank scroll" with blank scrolls. Only the label
  tells them apart ("arcane"), so scripts read it first (abianche's Artemis Drop Recycled). [ref]
- **Arcane Essence:** art name "arcane essence". Released scripts find it by that name (Glacier 4.0.2)
  or by type 3901 (Jase's recycle, 6/01/2026) or 12686 hue 2609 (Sir's copy, daklue's V1.1).
  distro-loot now tries the name first, then 12686. [ref]
- **Container labels:** "pouch (0 items, 0 stones)". Released scripts check `"(0 items"` for an
  empty container (wharlox, UOO Razor, Oct 2026). [ref]
- **Weapon abilities:** 3 per weapon, sharing one meter (60 s, down to 24 s). For Dual Wielding:
  - **Bladewhirl:** hits up to 4 other targets within 4 tiles for 100% weapon damage.
  - **Knightly:** +20% accuracy and melee damage in the enemy's front arc for 15 s, and raises aggro.
  - **Knave:** +35% melee damage from the enemy's side or rear arc for 15 s, and lowers aggro.
  [doc: [Dual Wielding codex](https://wiki.uooutlands.com/Template:DualWieldingCodex)]
- **Resource maps:** Ore Map, Lumber Map, Fishing Map, Skinning Map, each with a material tier. [doc: [Resource Maps](https://wiki.uooutlands.com/Resource_Maps)]

- **Pet commands:** All Kill sends pets at one target. All Patrol sends them to the spot you target
  and they attack any enemy they meet. All Guard only hits back. All Follow doesn't attack.
  [doc: [Follower Commands](https://wiki.uooutlands.com/Follower_Commands), 30 May 2025] Three released scripts say
  "All Patrol" and target the monster: roro's Bow Tamer Bot, dennozz's Auto Mage Attacker, Bapeth's
  map trap script (on self). [ref]
- **Vet supplies on yourself** heal at 25% of a bandage (about 18 points for this build, my sum) and
  take 5 s. They reach pets within 2 tiles only, and using them again too early cancels the heal under way.
  Still better per second than a self bandage with Veterinary (half effect, 10 to 15 s). [doc: wiki Veterinary,
  [14 Aug 2023 patch](https://uooutlands.com/news/patch-august-14-taming-overhaul-and-more/)]
- **Guard and follow:** released scripts leave pets on "All Guard Me" while the player walks around (Glacier, Bapeth,
  Artemis), so guarding pets follow. roro says "All Follow Me" first and "All Guard Me" a moment later, which
  pulls pets out of a fight before they guard. The wiki doesn't say that guard follows. Guard ends on
  recall or level change, and pets then follow. [ref + doc]
- **Patrol range:** the wiki gives no limit. The target can be a spot on the ground. [doc]
- **Patrol and peace:** pets on patrol stop attacking a pacified monster, pets on guard don't. So All Patrol on a
  target, then All Guard, and no peace before that. [game: Sir, 31 Dec 2026]
- **One patrol per fight is not enough:** 2.3 sent one and then stayed on guard. Sir: "it's not patrolling in correctly,
  and it's certainly not saying guard me after". Send it for every new target, as roro does, and say guard after a
  fixed time. 2.4 does that and feels good. [game: Sir, 31 Dec 2026]
- **A timed order in a long loop comes late:** the loop checks a timer only where the check stands. Start the timer at
  the order itself, not after the next label read, and repeat the check before and inside the slow parts. [engine test]
- **All Kill from close up:** the monster attacks you first when you are in its range. [doc: wiki Animal Taming]
- **Have the pets arrived?** Razor only gives distances from you, so a script can't see it directly. Judging it by the
  pet's distance went wrong in 2.3, so use a fixed time. [game + src]
- **Shepherd's crook:** since the 13 Jan 2025 patch, followers get the Herding bonus as long as a
  crook is activated in pack or hand, so an occasional check is enough. [doc]
- **Barding cooldowns:** 5 s between barding skills. Peace and provo wait 10 s after a success. Songs
  have their own 10 s. [doc + ref: Bapeth's and Jaseowns' cooldown files]
- **Barding bonuses:** discord gets +25 skill on a provoked or pacified target, peace +25 on a
  provoked or discorded one, provo +12.5 for each barded target. A creature that is discorded and
  also pacified or provoked takes 15% more damage from everyone. Peace and provo on the same
  creature replace each other. [doc: wiki Discordance, Peacemaking, Provocation]
- **Area peace** lasts only 2 s, within 8 tiles. Peace on one target lasts much longer. [doc]
- **Creature labels** show "provoked", "pacified" and "discord...", and "(bonded", "(tame" or
  "(summoned" on pets. [ref: Jaseowns, Artemis, Hayes, ProMess]

- **Weapon poison:** the weapon's context menu, entry 0, applies the first kind of poison potion you carry, so carry one kind.
  Works on fencing weapons and one-handed swords, lethal needs 95 Poisoning. Each hit has a 25% to 50% chance.
  [ref: Balan, Jaseowns, Glacier + doc: [Poisoning](https://wiki.uooutlands.com/Poisoning)] Tries are 4.2 s apart, the answers are
  "apply the poison" and "fail to apply", and a poisoned weapon's label says "poison charges". Two-handers sit in the
  left hand. [ref]
- **Explosion potions** (purple, type 3853): from 80 Alchemy they stick to the monster, and then players, you and pets aren't hit. 15 s
  cooldown, less with the codex Bandolier, and the label shows "next usable in". Damage to creatures rises with Alchemy. If the monster
  dies first the potion fizzles. Never let "Target Self" or a song run while its cursor is open. [doc: [Alchemy](https://wiki.uooutlands.com/Alchemy)
  + ref: Glacier, Jaseowns] No source says how far it can be thrown (scripts use 1 to 12 tiles) or whether it breaks peace.
- **Panacea** (Potion Codex, 80 Alchemy): a greater cure potion on bleed or disease cuts the rest of it by 20, 60 or 100%, once per 30 s.
  The buff is "panacea potion cooldown". [doc + ref: Glacier]
- **Weapon Codex:** needs 80 in the weapon skill and 80 Tactics, codex in the backpack. Commands are [FencingStance1 to 5, [FencingFinisher1 and 2
  (also Swords, Macing, DualWielding, Archery, Wrestling, Throwing) and [WeaponAbility1 to 3. The codex label shows the stance and finisher in use.
  Finishers need rank 5 in a stance. All abilities share one 60 s cooldown, about 30 s with 100 Arms Lore. Fang (fencing 5) is the stance for poisoned
  weapons. [doc: [Weapon and Parry Codex](https://wiki.uooutlands.com/Weapon_and_Parry_Codex) + ref: Glacier 4.0.2]
- **Archery:** bows reach 10 tiles, crossbows and the great bow 8. Stand still half a second to shoot, except with Skirmish. Bows and crossbows take
  no poison. Codex stances are Arcane, Fowling (defensive), Incendiary (hits another monster next to the target), Longshot and Maiming. Glacier switches
  to Incendiary while targets are provoked. [doc: [Archery](https://wiki.uooutlands.com/Archery) + ref: Glacier 4.0.2]
- **Bandaging someone else:** activating veterinary supplies cancels a bandage in progress, and no bandage can be used while supplies run.
  [doc: wiki, Veterinary] A script's hotkeys, skills and "Cancel Current Target" also take a target cursor that the player opened, for
  example to resurrect someone, so the script has to wait for it.
- **Chivalry skill needed:** Cleanse 60, Consecrate 65, Close Wounds 70, Enemy of One 75, Noble Sacrifice 80, Divine Fury 85,
  Holy Light 95. Tactics must reach the same number. 30 s cooldown each, cast at once, nothing interrupts it. Not enough symbols
  answers "You do not have enough holy". [doc: [Chivalry](https://wiki.uooutlands.com/Chivalry) + ref]
- **Bard plus chivalry without pets** is a known template: the wiki's Peaceadin and Tri-Bard, Glacier's Tribard Dexxer.
  The wiki says to fight one monster at a time and keep the peace. None of them has Poisoning. [doc + ref]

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
- I rewrote a script that worked. Sir, 31 Dec: "the original shag script worked pretty darn well. It shouldn't have
  taken much to give it a section with the patrol in". Add to a working script, keep its fight logic, and give every
  addition a switch. My simulated fights ranked the rewrites above the original, and play said the opposite. [game]
- I called tribard tamer 2.0 faster because one round was quicker in a simulation where nothing hit back.
  Test survival against monsters that hit, and compare versions on deaths.

## 6. Where each script stands

| Script | State |
| --- | --- |
| travel-home | Works in game |
| drop-off (repair, vault, safe, restock) | Works in game |
| distro-loot | Works in game. Everything Sir had was sent, the skinning map included. 12 Dec: loose items only (keeper pouches left alone), rares by type ID from nev0r's list, arcane scrolls sent, empty check as in released scripts |
| recycle-while-farming | Sir's Jaseowns script with Sir's keep levels, in use. 12 Dec: loose items only, weapons in hand never broken down, dual wield and throwing weapons from Jase's 6/01/2026 version, arcane scrolls no longer dropped |
| dexxer 1.4.13 | 1.4.12 worked in game (better survival, stays on target, a bit snappier). 1.4.13 uses Knightly instead of Knave (Sir's choice, 11 Dec), not tested yet |
| tribard/shagrath_bardtamer_helper 2.8 | 2.8 (Sir's wish): more health checks, order discord, provo, peace, and no bandage or cursor taken while Sir resurrects someone. Engine check only. Made from the original 1.3.1, which Sir says "worked pretty darn well". 2.0 to 2.2 were rewrites: each did better in simulation and Sir died with them in game, so they are dropped. Added to 1.3.1, each with a switch: roro's own patrol code (12 tiles, works in play says Sir), sent for every new target, then All Guard Me after 3 s, next target when the closest is a pet or out of sight, shorter provo partner search, target name read once, no-potion warning. Sir on 2.3 (31 Dec): "Feels better though", but the patrol was wrong and guard never came. 2.4 fixed those two, and Sir played it: "Starting to feel good now" [game]. It is for the Time Dungeon, so it has to be quick, and Sir wants guard 3 to 4 s after the patrol. 2.5 and 2.6 change only that. In the script engine guard came after a median 4.7 s in 2.4, 4.1 s in 2.5 and 3.7 s in 2.6, with bard skills as often as before. 2.7 adds the Agility potion, which 1.3.1 never drank. 2.6 and 2.7 not run in game. Change it only in small steps |
| bard-dexxer/bard_dexxer 1.4 | 1.4: set for archery (Sir's choice), fencing kept, swords and dual wield codex out for size. Engine check only. 1.1 (46 KB) is 1.0 with fewer comments and no indentation, because 1.0 arrived cut short in Sir's game. Sir on 1.1: "seems to work okay" [game]. 1.0: new 2 Jan 2027 for Sir's bard, dexxer, poisoner (no taming). Barding and targeting from tribard 2.7 with the pet parts out, chivalry from Glacier and Jaseowns, poison from Balan and Jaseowns (all given by Sir). Skills are read by the script. Runs without errors in the 2022 script engine, not run in game. Guesses: when to use Noble Sacrifice (60 lost), and that poisoning doesn't hold up the bard skills |
| bard-dexxer-alchemy/bard_dexxer_alchemy 1.0 | Bard Dexxer 1.1 with alchemy in place of chivalry (Sir on 1.1, 2 Jan: "seems to work okay" [game]). Adds explosion potions and Panacea, the rest as in 1.1. Runs without errors in the 2022 script engine, not run in game |
| bard-dexxer-alchemy/alchemy_discord_first 1.4 | 1.4: set for fencing, stance Fang. 1.3 (and bard_dexxer 1.3): Weapon Codex settings for stance, hurt stance, ability and finisher, defaults 1, 2, 1, 1. Engine check only. 1.2 (and bard_dexxer 1.2, which now has the same turn order): always fights the closest monster, looked up twice a second, never while a target cursor is open (sbt_TargetClosest 0 = the old way). Sir on 1.1: "Working okay" [game]. Copy of the alchemy script with Sir's turn order (2 Jan 2027): discord, provo, then peace. Setting sbt_BardOrder 2 gives discord, peace, provo. A provoked target gets no peace, so peace comes when provo fails or finds no partner. Both orders held in the 2022 script engine, not run in game |
| bard-dexxer-all/bard_dexxer_all 1.3 | 1.3: leaves Sir's own bandage and cursor alone when he resurrects someone. 1.2: clearer header and numbered settings sections (Sir's wish), same commands as 1.1. 1.1: looks for a closer monster and heals between all long steps, and a restart is quicker. Both 1.4 scripts in one: chivalry, alchemy, poison, barding, codex for five weapon classes with settings per weapon. Same actions, more health checks, fewer steps. Runs without errors in the 2022 script engine, not run in game |
| travel-next-spot | Not tested: farm runes farm1 to farm3 not set up yet. 12 Dec: recalls again if interrupted |
| red-escape-block, quick-escape-gate | Not tested. 12 Dec: red escape recalls to HOA GH and again if interrupted. Its detection matches Glacier 4.0.2 exactly |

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

From the wide study of released scripts (second pass, 12 Dec):
13. Rare names: nev0r's list gives the real art names and IDs, so rares now go by ID. [ref]
14. Keeper pouches: `findtype` digs into bags unless limited to depth 1. Loot scripts now are. [src + ref]
15. Interrupted recall: retry up to 5 times on "Your concentration is disturbed" (Glacier 4.0.2). [ref]
16. Dual wield weapons: Jase's recycle added them on 6/01/2026, Sir's copy predates that. Ported. [ref]
17. Jaseowns dexxer 4.6.0 (4/25/2025, "fix missing object error"): the fix is in the Herding
    crook code, which Sir's dexxer doesn't have. Nothing to port. [ref]
18. Red detection: Glacier 4.0.2 (Nov 2026) still uses the same PK radar as our red escape. [ref]
19. travel-next-spot's list survives between runs until Razor closes. [src]
20. The chest's empty label: released scripts check `"(0 items"`, which distro-loot already covers. [ref]

### Still open, only Sir or the game can answer
1. Which dexxer action still feels late: bandage, Chivalry spells or attacks.
2. Farm runes farm1 to farm3 and the `weapons` Dress list, then a test of travel-next-spot.
3. Red escape and the dungeon gate escape, tested in a safe spot.
4. Whether staff consider auto recall on reds within rule 3.3. Only staff can answer this.
5. Whether Knightly is unlocked on Sir's Dual Wielding codex.
6. Tribard tamer 2.4, guess: whether 3 seconds between All Patrol and All Guard Me fits every distance.

### Still open, no source settles it
1. Rares newer than nev0r's list. Typing `>item` in chat and targeting the item makes Razor print
   its name, graphic ID and hue. [src: Core/Commands.cs, `>` prefix on non-OSI shards]
