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
1. Type `[RecallCharge home` in chat yourself. Does it recall you home?
2. Your runebook needs runes named exactly `home`, `farm1`, `farm2` and `farm3`, and recall charges.
   The Storage Shelf's "Resupply Runebooks" option refills charges (wiki.uooutlands.com/Storage_Shelf).
3. Then press the keys for `travel-home` and `travel-next-spot`. The 5 second wait after each
   recall is my guess; tell me if it is too short or too long.

## 3. Drop-off
1. Stand on your tile at the guild. The first press asks you to target your keeper pouch
   (the trapped one inside your plain pouch).
2. Watch for each overhead message: repair, keepers moved to your pack, safe, shelf.
3. The vault step is switched off. Shift-click the vault (or open its context menu) and count which
   line "Add All in Backpack" is, starting from 0 at the top. Tell me the number and I'll switch it on.

## 4. Red escape (auto recall)
Your dexxer has no Tracking, so the red check uses Lord Glacier's method: Razor's
'Next Murderer Player Target' hotkey, once a second.
1. Open your dexxer script in Razor and paste the whole of `red-escape-block.razor` near the top,
   after its setup lines and before the fighting part. It runs on every pass, because your script
   ends with `replay`.
2. Test it with a friend nearby first if you can, or watch for "[ RED ALERT ]" over your head.
   It cancels your target, turns off war mode, recalls to `home` and stops the script.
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

## 5. Walk test
Press `walk-test` once somewhere open. If your character takes three steps north, tell me: a walked
route between spawn points would then be possible. If nothing happens, walking is off and the farm run
moves between spots by recall only.

## The rule to know about
Outlands rule 3.3 bans "reacting to in-game events through scripts or bots" and rule 3.4 says data must be
"acted upon manually by the player" (uooutlands.com/?p=1609). The red escape is a script reacting to an
in-game event. Many public Outlands scripts do the same (Lord Glacier's, Jaseowns'), but the written rule
is the risk, and it's yours to weigh.
