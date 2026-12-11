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

## 4. Red alert
Your dexxer has no Tracking, so use Razor's own option instead of the tracking alert:
Options tab, tick "Show Incoming People/Creatures". Razor's guide says it "will show the names of
players and creatures as they enter your screen", and to turn off the client's matching setting
so names don't show twice (razorce.com/help/options). Names show in their notoriety colour,
so watch for red ones and recall yourself.

### Tracking alert (only for a character with Tracking)
This part is a Razor setting, not a script. Lord Glacier's Dexxer Auto Pilot recommends it:
1. Razor, Display/Counters tab, Overhead Messages: tick Enabled.
2. Search Text `Now tracking`, click Add, message `RED ALERT: {3}`.
   `{3}` is the third word of the server's message, which Glacier's script uses for the player's name.
3. A second one: Search Text `Distance to destination`, message `{4} TILES AWAY!`.
4. Press `tracking-on` once when you arrive at a farm spot. When the alert shows, press recall yourself.
Razor's own guide covers Search Text, `{msg}` and the `{1}`, `{2}` word slots (razorce.com/help/displaycounters).
Glacier also gives hues (335 and 253); Razor's guide doesn't document a hue setting, so use one if you see it.

## Why the alert doesn't recall for you
Outlands rule 3.3 bans "reacting to in-game events through scripts or bots" and rule 3.4 says data must be
"acted upon manually by the player" (uooutlands.com/?p=1609). A recall that fires when a player appears
would be the script reacting; a warning you act on is not.
