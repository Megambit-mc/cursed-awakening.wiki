# Commands

Every command in the mod starts with **`/ce`** and is **for operators only** (permission level 2; in singleplayer, with cheats on). A regular player doesn't need any: everything is done with the keys and the **K** screen.

> **Optional player at the end:** commands that touch a player accept one or more at the end: `/ce grade set 5 Steve`, `/ce setstat all 200 @a`, `/ce stats @p`. Without it they act on whoever types them. Whoever types it sees who was changed and the changed player gets a notice with the command; queries (`get`, `stats`, `grade`, `mastery`, `color`, `fingers`, `quest`, `exorcism` alone) don't notify. They also work from the server console by naming the player. **Not for** `/ce npc`, `/ce config`, `/ce balance` or `/ce technique list`.

`< >` is required; `[ ]` is optional; `a|b` = one of the two.

## Cursed energy
| Command | What it does |
|---|---|
| `/ce get` | Shows your current and max CE |
| `/ce set <amount>` | Sets your CE to that amount |
| `/ce add <amount>` | Adds (or removes, with a negative number) CE |
| `/ce toggle reinforcement` | Turns Reinforcement on or off |
| `/ce toggle rct` | Turns the Reverse Technique on or off |
| `/ce color` | Shows your energy color |
| `/ce color set <n>` | Changes your energy color (palette number, from 0) |

## Level, stats, grade and Mastery
| Command | What it does |
|---|---|
| `/ce stats` | Shows your stats, level and unspent points |
| `/ce upgrade <stat>` | Spends one point on that stat (like the **+** on the K screen) |
| `/ce setstat <stat> <value>` | Sets a stat to that value (up to 200) |
| `/ce setstat all <value>` | Sets every stat to that value |
| `/ce level set <level>` · `/ce level add <levels>` | Set or add levels (your current level is in `/ce stats`) |
| `/ce exp set <exp>` · `/ce exp add <exp>` | Set or add EXP |
| `/ce grade` · `/ce grade set <0-5>` | View or change your grade: 0 ungraded, 1 Grade 4, 2 Grade 3, 3 Grade 2, 4 Grade 1, 5 Special Grade |
| `/ce mastery` · `/ce mastery set <1-10>` · `/ce mastery add <xp>` | View, set the rank or add Mastery XP |

**Stats:** `physical`, `reinforcement`, `output`, `control`, `production`, `rct`, `sensing`, `luck`, `barrier`. The command suggests them as you type.

## Innate technique
| Command | What it does |
|---|---|
| `/ce technique awaken` | Awakens a random technique (like leveling up) |
| `/ce technique set <id>` | Gives you that technique |
| `/ce technique list` | Lists every technique with its id |
| `/ce technique select <slot>` | Selects the ability in that slot of the list (from 0) |
| `/ce technique select next` | Moves to the next ability |

| Technique | `<id>` |
|---|---|
| Limitless | `limitless` |
| Shrine | `shrine` |
| Ten Shadows | `ten_shadows` |
| Ratio Technique | `ratio` |
| Cursed Speech | `cursed_speech` |
| Granite Blast | `granite_blast` |
| Blood Manipulation | `blood` |
| Copy | `copy` |
| Cursed Spirit Manipulation | `curse_manipulation` |
| Judge's Technique | `judgement` |
| Straw Doll | `straw_doll` |
| Boogie Woogie | `boogie_woogie` |
| Projection Sorcery | `projection` |
| Idle Death Gamble | `idle_gamble` |
| Construction | `construction` |
| Angel | `angel` |
| Mythical Beast Amber | `mythical_beast_amber` |
| Star Rage | `star_rage` |
| Ice Formation | `ice_formation` |
| Comedian | `comedian` |
| Sky Manipulation | `sky_manipulation` |
| Black Bird Manipulation | `crow_manipulation` |
| Auspicious Beasts | `auspicious_beasts` |
| Love Rendezvous | `love_rendezvous` |
| Cursed Corpse Manipulation | `cursed_corpse` |
| Brain Transplant | `body_transfer` |
| Disaster Flames (Jogo) | `disaster_flames` |
| Disaster Plants (Hanami) | `disaster_plants` |
| Disaster Tides (Dagon) | `disaster_tides` |
| Idle Transfiguration (Mahito) | `idle_transfiguration` |

## Origin, species and traits
| Command | What it does |
|---|---|
| `/ce origin <id>` | Changes your origin: `sorcerer`, `body` (sorcerer with a body Heavenly Restriction), `heavenly` (energy Heavenly Restriction), `vessel` (Potential Vessel) |
| `/ce host <id>` | Changes a Vessel's host: `none`, `sukuna`, `ryu`, `uraume`, `angel`, `yorozu`, `uro`, `kenjaku`, `kashimo` |
| `/ce fingers` · `/ce fingers <0-20>` | View or set Sukuna's fingers (only a Vessel without another host) |
| `/ce species <id>` | Changes your species: `human` or `curse` |
| `/ce trait add <id>` · `/ce trait remove <id>` | Gives or removes a trait |

**Traits:** `six_eyes`, `electric` (Electric Energy), `rough` (Rough Energy), `great_output`, `immense_reserve`, `lineage_gojo`, `lineage_zenin`, `lineage_inumaki`, `lineage_kamo`.

## Exorcism Record
| Command | What it does |
|---|---|
| `/ce exorcism` | Shows your Exorcism Record |
| `/ce exorcism add <curse>` | Writes a curse type into your Record (the command suggests the names) |
| `/ce exorcism all` | Writes them all |
| `/ce exorcism clear` | Empties your Record |

## Testing and missions
| Command | What it does |
|---|---|
| `/ce npc <technique> [grade 1-5] [mastery 1-10] [faction]` | Spawns a sorcerer NPC with that technique (same `<id>` as the table above). Optional: its grade, its Mastery and, after the Mastery, its faction: `jujutsu` or `renegade` (renegade by default) |
| `/ce quest` | Status of your Jujutsu High missions |
| `/ce quest skip` | Skips the current mission (no reward) |
| `/ce quest reset` | Starts the missions over |

## Server and balance
| Command | What it does |
|---|---|
| `/ce config reload` | Re-reads `config/jjk.json` without restarting (see the [Server Guide](Server-Guide)) |
| `/ce balance sim` | Balance simulator: writes to the server's `jjk_balance/` folder how many hits it takes to kill between typical profiles (players of each grade, NPCs, disasters and bosses) |
| `/ce balance hit` | Explains your last hit's damage step by step |

## Examples
- Try a technique from scratch: `/ce technique set limitless` → `/ce grade set 5` → `/ce mastery set 10` → `/ce level set 60`.
- Be Sukuna's Vessel with 10 fingers: `/ce origin vessel` → `/ce fingers 10`.
- Fight a Special Grade Jujutsu High Gojo NPC: `/ce npc limitless 5 10 jujutsu`.
