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


## Guild drop-off (replaces the Organizer and Restock agent version)

Sir lands on one tile in the guild house with a repair bench, a Magic Item Vault, a bank
deposit item, a storage shelf and distribution chests in reach. What each does, from the
Outlands wiki:
- Repair Bench (https://wiki.uooutlands.com/Repair_Bench, edited 7 Sep 2024): double-click
  "to automatically repair all items a player has equipped and in their backpack". Must be
  locked down in a house. Uses 1 charge per use (up to 5000); repair kits add 10 charges.
- Magic Item Vault (https://wiki.uooutlands.com/Magic_Item_Vault): shift-click, "Add All in
  Backpack". Only house Co-Owners can use it. Takes only identified, fully repaired, undyed
  magic weapons, armor, shields, spellbooks and instruments. So repair comes first.
- Bank Deposit Safe (https://wiki.uooutlands.com/Bank_Deposit_Safe, edited 4 Apr 2025):
  drop gold, checks, doubloons or Prevalia coins on it, or shift-click "Add All in Backpack",
  and it goes to your own bank box. House Friends, Co-Owners and Owners can use it.
- Storage Shelf (https://wiki.uooutlands.com/Storage_Shelf, edited 16 Jul 2026): you set a
  Loadout; "Begin Resupply" fills your pack up to it. The setting "Resupply Runebooks"
  refills runebook charges from recall scrolls on the shelf. A guild guide
  (https://sites.google.com/view/bearguild/guides/newplayer-guides/how-to-use-the-supply-shelf)
  says a single click opens a menu with restock and resupply, and restock asks you to target
  yourself to put your backpack's supplies back on the shelf.
- Distribution Chest (https://wiki.uooutlands.com/Distribution_Chest, edited 10 Mar 2026):
  splits its contents among a list of players, with an option to send everything to their
  bank boxes. It is made for sharing loot, and it's run from a menu of buttons. Left out for
  now: it's unconfirmed that you can name only yourself, and the button numbers are unknown.

Razor: `menu (serial) (index)` picks a context-menu entry (https://www.razorce.com/guide/commands/).
Sir's dexxer script runs `menu weapon_equipped 0` on Outlands, so the command works there and
the count starts at 0. `target 'self'` appears in that page's own cast examples.

Unconfirmed in drop-off.razor:
- the menu positions of each entry (Sir counts them; the script stops until they're set)
- whether `menu` accepts a setvar name the way `dclick` does (Sir's script passes a variable
  made by `setvar!`, which suggests yes)
- whether the thing Sir calls the bankbox is a Bank Deposit Safe
- whether Sir is a Co-Owner of the guild house (the vault needs it; the safe needs Friend)
- whether 1.5 s is long enough between steps
- what shelf restock takes from the backpack (only shelf supplies, or loot too)


## Breaking down magic items and essence (sources, 2026-12-11)

- Recycling (https://wiki.uooutlands.com/Recycling, edited 29 Jun 2026): any crafting tool,
  no skill needed. Double-click the tool, recycling menu at the bottom left. Modes include
  single item, Recycle All, Recycle All Magical and Recycle Entire Backpack; the last three
  "could destroy useful gear". Items must be fully repaired. "Better quality magical items
  yield more essence." No tier names are given.
- Arcane Essence (https://wiki.uooutlands.com/Arcane_Essence, edited 8 May 2026): from
  recycling identified magic items; "Arcane Essence will appear in your backpack". Recharges
  Aspect Gear and buys Echoes. Nothing on banking it.
- Bank Deposit Safe takes only gold, checks, doubloons and Prevalia coins, so it won't take essence.
- Magic Item Recycler (https://wiki.uooutlands.com/Magic_Item_Recycler, edited 7 Sep 2024):
  house furniture. Shift-click "Add All in Backpack"; items marked green get recycled, red
  are kept; it can identify with stored wand charges; "Begin Recycle" is a menu button.
  BEAR guide (https://sites.google.com/view/bearguild/guides/newplayer-guides/your-post-dungeon-recycler-routine)
  uses "Add All Unidentified Items From Backpack", which "only takes magic items that you aren't using".
- Not found in any source: the names of quality tiers, or how to set the recycler's keep
  rules by quality. Sir decides which tiers to keep.
- Scripting the crafting-tool or recycler menu needs gump and button numbers nobody has yet.


## Sir's breakdown: Jaseowns "Item Recycle while Farming" (run in game, 2026-12-11)

Sir runs this while out farming. Tested patterns it shows:
- keep rules are flags at the top (jase_save_*): Sir keeps supremely, exceedingly (accuracy);
  vanquishing, power, force (damage); greater and lesser slaying; invulnerability, fortification
  (protection); exceptional; aspect items are never recycled.
- keepers go to a pouch in the backpack (hue 38 first, else hue 0), or the backpack if none.
- breakdown: double-click a crafting tool (types 4032|3997|7864|4148|4136), `waitforgump 949095101`,
  `gumpresponse 3 949095101`, `wft 500`, `target item`; `gumpclose 949095101` at the end.
- essence: `findtype 12686 backpack 2609`, `dclick`, `wft 500`, `target self` (Sir has this off).
- at the end it plays scripts listed in `jaseowns_PreviousScript` with `hotkey`, and Razor's
  `hotkey 'Play Script: <folder>\<name>'` starts another script.

drop-off.razor now moves keepers from that pouch to the backpack (same pouch rule, same type
numbers) before the vault step, and can use essence on yourself (off by default).
Unconfirmed: whether the vault's "Add All in Backpack" would have reached inside the pouch anyway;
whether a plain hue-0 pouch could be a trapped pouch rather than the loot pouch.


## Pouches: which is which (2026-12-11)

- Sir's dexxer script escapes paralysis with `if findtype "pouch" backpack 38` then `yell "[pouch"`.
  So hue-38 pouches are Sir's trapped escape pouches.
- The Jaseowns recycle script saves keepers into the first hue-38 pouch it finds, else a hue-0
  pouch. With trapped hue-38 pouches in the pack, keepers land in an escape pouch (Sir thinks
  they go "in a trapped pouch inside my plain pouch"). A later `[pouch` could use that pouch.
  What happens to a trapped pouch's contents when it's used is unconfirmed.
- Dropped (Sir keeps valuables in a trapped pouch on purpose, as protection from reds and thieves). Old suggestion: replace its pouch-finding block with one line,
  `@setvar! itemsGoInHere keeperbag`, after setting `keeperbag` once with `setvar 'keeperbag'`
  on a plain bag. Lord Glacier's script also keeps loot in a separate bag, not a pouch.
- drop-off.razor no longer looks for pouches. It reads keepers from `keeperbag` only.

## Lord Glacier's Dexxer Auto Pilot 2.2.5 (reference Sir shared, 2026-12-11)

A released Outlands script with the same loop as Sir's goal ("Infinite Loop": unload, repair,
resupply, Chivalry gate back). Its loadout reset, used here as evidence:
- `findtype "bank deposit safe" ground -1 -1 2 as safe`, `menu safe 0`
- `findtype "repair bench" ground -1 -1 3 as RepairBench`, `dclick RepairBench`; message when
  nothing needs repair: "You do not have any items equipped or in your backpack in need of repairs."
- `findtype "storage shelf" ground -1 -1 2 as shelf`, `menu shelf 0`, `wft 500`, `target self`,
  `gumpclose 3232825965`, then `menu shelf 1`
- Magic Item Recycler: found as "ornate elven chest|magic item recycler", gump 4045111101
- It has no Magic Item Vault step, so the vault's menu position is still unknown.


### Update: Sir's keeper pouch (2026-12-11)
Sir: the recycle script puts saved items "in a trapped pouch, inside my regular pouch". It finds
it with `findtype "pouch" backpack 38`, so that search does reach nested containers.
- `[Pouch` (https://wiki.uooutlands.com/Commands): "Will search for a random trapped pouch in the
  player's backpack and trigger it". The wiki doesn't say whether pouches inside other pouches
  count. If they do, the keeper pouch can be the one picked. What triggering does to the items
  inside is unconfirmed.
- Patch notes Jan 26/27 (https://uooutlands.com/news/patch-january-26-27/): trapped pouches no
  longer damage their owner but still break paralyze.
- drop-off.razor now reads keepers from the one pouch Sir targets (`keeperbag`), never by hue.
- Unconfirmed: whether lifting items out of a trapped pouch without opening it works, and whether
  the client still lists its items after a relog (opening it would trigger it).
- Sir (2026-12-11): yes, `[pouch` has popped the keeper pouch. So pouches inside other pouches
  do count for `[Pouch`. What happens to the keepers when it pops is still to confirm with Sir.
- Sir (2026-12-11): when `[pouch` popped the keeper pouch, the keepers stayed inside. Only the
  trap is used up. No change needed.
