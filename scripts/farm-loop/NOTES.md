# Farm loop: notes and status

Goal: one key press runs a loop with the player at the keyboard: go to a farm spot, farm,
recall home, drop off loot, restock, go to the next spot. Character: Fortune-aspect dexxer
(Chivalry 120, Camping 120, Tactics 100, Healing 80, Anatomy 80).

Built one piece at a time. Each line below says where it comes from, or that it isn't confirmed.

## Evidence from Sir's working dexxer script (Jaseowns-based v1.4.6, run on Outlands)

A script that runs in game is evidence of what Outlands' Razor accepts. From it:
- `say '[abilitieshotbar'`, `say "[WeaponAbility1"`, `yell "[EnemyofOne"`, `yell "[pouch"`: Razor's
  `say`/`yell` do send `[` commands to the server. This backs the `[RecallCharge` travel scripts.
- `@hotkey 'Target Closest Non-Friendly Monster'` then `attack lasttarget`, with
  `insysmsg "No one matching that was found"` when nothing is near. The Outlands FAQ lists
  "Target Closest" as disabled, but this script uses it, so that FAQ line looks out of date or
  narrower than it reads.
- `getlabel` on the target and skipping it if the label has "(summoned", "(bonded" or "(tame".
- `findtype "clean bandage%s%" backpack` (the bandage's name) and `hotkey 'Bandage Self'`.
- `findtype "corpse" ground -1 -1 2 as jorpse`: finds a corpse within 2 tiles.
- `lift item 2000` then `drop backpack -1 -1 -1`: drops a held item into the backpack.
- Holy symbol count read from the Chivalry hotbar gump (`say "[ChivalryHotbar"`, gump 1387930325,
  `ingump "5/12"`).
- Death: `while dead` ... `gumpresponse 1 2957810225`.

## Piece 1: travel (built, not tested in game)

- `[RecallCharge <name>` "Will attempt to use a book or tome charge to cast the Recall spell",
  using the first rune with that name in a runebook or runetome in your backpack.
  Source: https://wiki.uooutlands.com/Commands
- Recall cast from a runebook needs 0 Magery; a runebook holds up to 16 runes and up to 10
  recall scrolls. Source: https://wiki.uooutlands.com/Runebook
- Sacred Journey (Chivalry 90+, 5 Holy Symbols, 30-second cooldown per Chivalry ability) makes a
  30-second gate to towns, shrines, dungeons, or one custom spot set with "Set Custom" in its menu.
  It is picked from a menu, so it is harder to script than RecallCharge.
  Source: https://wiki.uooutlands.com/Chivalry
- Camping as travel: not confirmed. The Outlands wiki Camping page didn't load.

Not confirmed, test in game:
1. Type `[RecallCharge home` in chat yourself first. Does it recall you?
2. Run `travel-home.razor`. Does Razor's `say` trigger the command the same way?
3. Run `travel-next-spot.razor` three times. Does it go farm1, farm2, farm3, then back to farm1?

## Script 2: drop-off (built, not tested in game)

`drop-off.razor` moves loot into a chest, then tops up supplies from another chest. It uses two
Razor agents instead of moving items one by one:

- Organizer agent: "moves items from one container to another"; set its list with "Add (Target)"
  and its destination with "Set Hot Bag". Source: https://www.razorce.com/help/agents/
- Restock agent: drags items from a container into your backpack up to a set amount (33 wanted
  and 10 carried means it moves 23). "Restock Now" then asks you to target the container to pull
  from. Source: https://www.razorce.com/help/agents/
- Script commands `organizer 1`, `restock 1` and the `queued` check ("whether a queue (restock,
  organizer, etc.) is active"). Sources: https://www.razorce.com/guide/commands/ and
  https://www.razorce.com/guide/expressions/
- `varexists`, `setvar` and using a variable name in quotes in place of a serial.
  Sources: https://www.razorce.com/guide/expressions/ and https://www.razorce.com/guide/variables/
- Outlands' list of disabled Razor features (Target Closest, Target Share, Auto Bandage, Autoloot,
  Health Checks, InJournal checks) doesn't include the Organizer or Restock agents.
  Source: https://wiki.uooutlands.com/Faq

One-time setup in Razor's Agents tab:
1. Organizer 1: "Add (Target)" one of each loot type you want stored (gold, gems, and so on),
   then "Set Hot Bag" on your loot chest.
2. Restock 1: "Add (Target)" a bandage and set the amount to carry; do the same for Holy Symbols
   and anything else you want topped up. Leave its hot bag empty so items go to your backpack.

Not confirmed, test in game:
1. Does Organizer take the items from your backpack? The help page says only "from one container
   to another".
2. Does `target 'supplychest'` answer Restock's target cursor? Variables work in place of serials
   for `dclick`; using one with `target` is my reading of the guide.
3. Does `queued` stay true until each agent finishes?

Left out for now:
- Recall scrolls as runebook charges. I haven't found a source for how to load them into a book
  on Outlands, so the script doesn't try.

## Script 1: farm run (not started)

Recall to the next farm rune, fight, recall home when nearly full, low on bandages or hurt.
Open problem: Outlands disables Target Closest (FAQ), and I haven't found a documented way yet
for a script to pick the next monster.
