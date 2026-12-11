# UO-Scripts

Razor scripts for UO Outlands, written for the Razor assistant that ships with the Outlands client.

Outlands only allows its own launcher and Razor; other tools are banned. Only skill training may run
unattended; every other script here is meant to be started with a key press while you play.
See the shard's Code of Conduct and Shard Rules: https://uooutlands.com/?p=1609

## Scripts

| File | What it does | Runs |
| --- | --- | --- |
| `scripts/status-check.razor` | Warns over your head if poisoned, hurt, nearly overweight or low on bandages | Once per key press |
| `scripts/bandage-self.razor` | Bandages yourself once | Once per key press |
| `scripts/cure-self.razor` | Drinks a cure potion only if you are poisoned | Once per key press |
| `scripts/train-hiding.razor` | Trains Hiding until a goal you set | Loops (skill training only) |
| `scripts/farm-loop/` | Travel, drop-off, breakdown and red escape scripts for farming; start with `SETUP.md` | Once per key press |

None of these has been run in game yet. Item names such as `'bandage'` must match what Outlands
calls the item; if they don't, use the item's graphic ID.

## References

- Outlands wiki, Razor Scripting: https://wiki.uooutlands.com/Razor_Scripting
- Razor CE Scripting Guide: https://www.razorce.com/guide/
