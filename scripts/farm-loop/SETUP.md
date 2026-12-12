# Setting up the farm-loop scripts

A checklist for the first time in game. Nothing here has been run yet, so each step says what to watch for.
Do the steps in order: each one only needs the ones before it.

## 1. Add the scripts to Razor
Add each `.razor` file in this folder as a script in Razor's Scripts tab, the same way you added
the Jaseowns scripts. Keep the file names, because one script can start another by name:
Jase's scripts do this with `hotkey 'Play Script: <folder>\<name>'`.

Then give each one a key in Razor's Hot Keys tab (highlight it, press the key, click Set).
Source: razorce.com/help/hotkeys.

## 2. Check travel by hand first
1. Type `[RecallCharge HOA GH` in chat yourself. Does it recall you home? (Done: it works.)
2. Your runebook needs runes named exactly `HOA GH`, `farm1`, `farm2` and `farm3`, and recall charges.
   The Storage Shelf's "Resupply Runebooks" option refills charges (wiki.uooutlands.com/Storage_Shelf).
3. Then press the keys for `travel-home` and `travel-next-spot`. Each waits 2.5 seconds after the
   recall (Recall casts in 2 seconds, wiki.uooutlands.com/Template:SpellCircles), recalls again if a
   hit broke the cast (up to 5 times, as Glacier's Dexxer Auto Pilot 4.0.2 does), then re-equips.

## 3. Drop-off, in two steps
The Distribution Chest is too far from the drop-off tile, so there are two scripts.
1. **distro-loot**, next to the Distribution Chest, after drop-off. The first press asks you to
   target the chest you use. It stops unless the chest is empty, moves Arcane Essence, loose
   backpack loot of the types on Lord Glacier's loot list (weapons, armor, reagents and blank scrolls
   taken off), rares by type from nev0r's item list, and arcane scrolls into the chest, then sends
   (button 1, three times). It only takes loose items, never what is inside your keeper pouches.
2. **drop-off**, on your tile (run it first): repair, gold to the bank safe, shelf refill.

## 4. Red escape (auto recall)
Your dexxer has no Tracking, so the red check uses Lord Glacier's method: Razor's
'Next Murderer Player Target' hotkey, once a second.
1. Open your dexxer script in Razor and paste the whole of `red-escape-block.razor` near the top,
   after its setup lines and before the fighting part. It runs on every pass, because your script
   ends with `replay`.
2. Test it with a friend nearby first if you can, or watch for "[ RED ALERT ]" over your head.
   It cancels your target, turns off war mode, recalls to `HOA GH` and stops the script.
3. Farming in a dungeon: you can't recall there except near a golden Dungeon Moongate
   (wiki.uooutlands.com/Dungeon_Moongates). Set `redEscapeInDungeon` to 1 at the top of the block,
   and on a red it runs `quick-escape-gate` (Jase's script) instead. That script takes a moongate
   within 2 tiles, then runs `travel-home` from the town you land in. Farther away it says
   "Move closer!" and keeps trying while you walk to the gate.
4. Extra, optional: Razor's Options tab has "Show Incoming People/Creatures", which "will show the
   names of players and creatures as they enter your screen" (razorce.com/help/options).

### Tracking alert (only for a character with Tracking)
1. Razor, Display/Counters tab, Overhead Messages: tick Enabled.
2. Search Text `Now tracking`, click Add, message `RED ALERT: {3}`.
3. A second one: Search Text `Distance to destination`, message `{4} TILES AWAY!`.
4. Press `tracking-on` once when you arrive at a farm spot.
Razor's guide covers Search Text, `{msg}` and the `{1}`, `{2}` word slots (razorce.com/help/displaycounters).

## 5. Breakdown while farming
`recycle-while-farming.razor` is your Jaseowns recycle script with one change you asked for: armor is kept
or broken down by type first, then by quality. Use it the way you use your copy now, between fights.
1. The settings are at the top. `keep_plate_from` and `keep_leather_from` say the lowest quality to keep
   (0 = keep none, 1 = defense and up ... 5 = invulnerability only). Every other armor type is set to 0,
   so it is all broken down, hardening included.
2. Keepers go into the keeper pouch the distro-loot script asked you for. Run distro-loot once first, or the
   script falls back to Jase's rule (the first hue-38 pouch, then a plain one).
3. Watch the first run: it shows "Item:" and "Saving:" over your head for each piece.

The scripts don't move your character: you walk between fights yourself.

## The rule to know about
Outlands rule 3.3 bans "reacting to in-game events through scripts or bots" and rule 3.4 says data must be
"acted upon manually by the player" (uooutlands.com/?p=1609). The red escape is a script reacting to an
in-game event. Many public Outlands scripts do the same (Lord Glacier's, Jaseowns'), but the written rule
is the risk, and it's yours to weigh.
