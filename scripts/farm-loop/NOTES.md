# Farm loop: notes and status

Goal: one key press runs a loop with the player at the keyboard: go to a farm spot, farm,
recall home, drop off loot, restock, go to the next spot. Character: Fortune-aspect dexxer
(Chivalry 120, Camping 120, Tactics 100, Healing 80, Anatomy 80).

Built one piece at a time. Each line below says where it comes from, or that it isn't confirmed.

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

## Later pieces (not started)

- Drop off loot at home
- Restock (bandages, holy symbols, recall scrolls as runebook charges)
- Farm at the spot. Known limits: Outlands disables Target Closest and Autoloot (FAQ).
