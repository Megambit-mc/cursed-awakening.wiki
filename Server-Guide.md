# Server Guide

## Installation
The mod goes **on the server and on every client**, with Fabric API 0.116.17 or newer. Mod Menu, EMI and REI are optional and client-only.

Cardinal Components, Player Animation Library and Biolith come **inside the mod**. If another mod in the pack brings an incompatible version of one of them, the game tells you which mods clash when it starts instead of crashing mid-game.

## Terrain
- `/gamerule jjkTerrainDamage false` turns off **all** terrain damage from techniques.
- Adventure mode, spawn protection and `mobGriefing` (for NPCs) are also respected.
- **Large-scale destruction** (open Shrine, Fuga, Black Hole, Meteor, Uzumaki…) is spread over several ticks, at most 1,500 blocks per tick (`World` section of `config/jjk.json`). Uraume's ice melts on its own after about 2 minutes and disappears if the server restarts.
- Domains and the Veil keep a **temporary copy of the terrain** in `<world>/jjk_domains/` and always restore it, even if the server crashes. The folder clears itself.

## Balance: `config/jjk.json`
- Created on first start with every value in the mod (damage, costs, cooldowns, chances, curse spawning…). Each version adds new keys without touching the ones you changed.
- **Quick multipliers** in the `Multiplicadores` section: `DAMAGE` (all technique damage), `COST` (CE costs), `COOLDOWN` (cooldowns), `PLAYER_DAMAGE_TAKEN` (damage players take), and one per technique (`TECHNIQUE_DAMAGE`) and per ability (`ABILITY_DAMAGE`, using the Spanish name: `"Azul": 1.5` for Blue).
- **`/ce config reload`** reloads it without restarting. Max health changes need a restart.
- Deleting a key resets it to its default. If the file has an error, the mod uses the defaults and doesn't overwrite it.
- The server sends its balance to each player on join, so the K screen shows the server's numbers.
- In singleplayer you can also edit it from **K → Settings → Mod balance** (or Mod Menu's *Configure* button). On a dedicated server that screen is read-only.

## Commands
They all start with `/ce`, are **for operators only**. Those that touch a player accept one at the end (`/ce grade set 5 Steve`, `@a`, `@p`), also from the console; without it, they act on whoever types them. They're for testing (level, grade, technique, origin, test NPCs…) and for the server (`/ce config reload`, `/ce balance sim`). The full list, with the ids for techniques, hosts and traits, is in **[Commands](Commands)**.

## Performance and cheating
- Spending or regaining CE sends an 8-byte update, and the server's particles are bundled into one packet per player each tick: less traffic in big fights.
- The server checks how long you really held V (a modified client can't fire fully charged techniques instantly) and the mod's screens ignore spammed clicks.

## PvP
With server PvP off, players (Curse players included) can't damage each other.
