# Spawning: when and where things appear

How curses, sorcerer NPCs, disaster curses and bosses appear.

## Curses
They spawn like any Overworld monster (they share the game's monster cap). Each attempt goes through these checks:
1. **Never on Peaceful.**
2. **Their spot:** some only near or inside water, at night, under a roof (caves, dense forests, houses), under open sky, **near villages** (the Whisper) or **while it rains** (the Rain Woman). Most, anywhere.
3. **Light:** in the dark or at night, always. In daylight, much less: Grade 4 and 3 curses 25% of the time and the rest 12%.
4. **Your grade:** Grade 4 and 3 curses always spawn; **Grade 2**, if a Grade 4+ sorcerer is nearby (64 blocks); **Grade 1**, Grade 3+; **Special Grade**, Grade 2+. A beginner won't meet a Gashadokuro.
5. **Local cap:** none spawn if there are already many curses within 48 blocks: 8 by day and 20 at night.

**More small curses.** Grade 4 and 3 curses spawn 50% more often everywhere, and **pack** curses (Fly Head, Cursed Moth, Crawling Curse, Cursed Cockroach, the Grade 4 spirit) sometimes spawn with **a whole nest** of their kind around them (2–4 more).

**Groups:** some spawn together, and pack curses call their kind when they find you or get hurt.

**Swarms grow with your grade.** Fly Head, Cursed Moth, Crawling Curse, Cockroach, Squid, Centipede, the Grade 4 spirit and Floating Eye spawn in groups based on the grade of the nearest sorcerer:
| Your grade | Fly Heads and Moths | The rest |
|---|---|---|
| Ungraded or Grade 4 | 1–3 | 1–2 |
| Grade 3 | 2–5 | 2–4 |
| Grade 2 | 5–9 | 4–6 |
| Grade 1 | 7–12 | 6–8 |
| Special Grade | up to 12 | 8–12 |

At most 16 per group (12 for flying ones). The extras that join because of your grade give **half EXP** and **drop no Cursed Residue**.

**Cursed biomes.** The six new biomes spawn many more (twice as many can gather at once):
| Biome | What spawns more |
|---|---|
| **Cursed Wasteland** | **Every curse, three times as often and in daylight too**; especially Crawling Curses, Floating Eyes, Mouth Curses, Hanged Men, Many-Armed Curses and Gashadokuro |
| **Residue Marsh** | Drain Hand, Warty Toad, River Drowned, Cursed Squid and Red-Mouthed Worm; rarely Eso and Kechizu |
| **Cedar Forest** | Cursed Moth, Cursed Umbrella and Cursed Hanged Man; rarely Tamamo-no-Mae |
| **Primeval Forest** | Cockroaches (the only place they spawn on their own), Cursed Centipede, Ceiling Spider and Ko-Guy; rarely Kurourushi |
| **Volcanic Slopes** | Crushing Hulk and Cursed Pelican; rarely Akuro-o |
| **Disaster Reef** | River Drowned and Cursed Squid |

What each curse needs (night, water, your grade) still applies: Cedar Forest moths only come out at night and Tamamo-no-Mae only with a Grade 2 sorcerer nearby. See [World](World).

The curses of each structure (Sugisawa, the hospital, the cemetery, Eishu, the Sealing altar…) are listed in [World](World); they also need a sorcerer of high enough grade nearby.

The Grade 1 curses Ubusunagami, Geto's Semi-Grade 1 Curse and the Head Necklace Curse, and the Special Grade **Finger Bearer**, also spawn on their own.

**They don't spawn on their own:** the Eishu Cursed Womb (only in the Reformatory), disaster curses (below), curses summoned by others (Kurourushi's cockroaches), Geto's curses and the [gestation](Gestation) companion.

## Sorcerer NPCs
- Every 30 s, for each player in the Overworld, there's a 12% chance one appears on the surface, 24–40 blocks away. At most 2 around: in practice, **one every ~4 min**.
- **Grade:** yours ± 1 (ungraded, you see Grade 4).
- **Faction:** half **Jujutsu High** (they hunt curses, renegades and Curse players; they won't attack you unless you hit them) and half **renegades** (they attack everyone). Some renegades are of the Curse species (☠ in their name).
- They carry a random technique, their **personality**, traits and, if their technique has one, their weapon (Nanami, Mei Mei, Yuta, Nobara, Megumi).
- They despawn when nobody is around.

## Disaster curses
They don't spawn at random: they **awaken at their spot** when a **Grade 2 or higher** player gets close (24 blocks), a few seconds after arriving. Each spot won't awaken its curse again for **5 in-game days**.
| Disaster | Their spots |
|---|---|
| **Jogo** | Ruined portals (Nether too) · his **crater** in the Volcanic Slopes |
| **Hanami** | Jungle temples · its **hollow tree** in the Primeval Forest |
| **Mahito** | Witch huts, at night · his **sewers**, at any time |
| **Dagon** | Warm oceans (if you're in the water or a boat, unlikely) · his **sunken ruin** in the Disaster Reef |

When they awaken they warn nearby players and **guard their spot** (they don't stray more than 28 blocks). Dagon is born as a **cocoon** and Mahito brings 8 transfigured humans.

## Bosses
They only exist for **Special Grade** players. There are two ways to meet them:
- **Wandering:** every minute, a 2% chance per Special Grade player in the Overworld: **one every ~50 min** on average. After that, the same player won't meet another for 3 in-game days. It appears 24–36 blocks away, warns everyone and **comes for that player**.

  | By day | At night |
  |---|---|
  | Yuta (35%), Maki (16%), Gojo (the rest) | Kenjaku (25%), Toji (11%), Geto (32%), Sukuna (32%) |
- **Guardians:** each boss has its structure with a **Boss Altar**. A Special Grade player wakes it by **right-clicking the altar**, and its guardian comes out, stronger. See [Bosses](Bosses).

## For servers
All of this can be tuned in `config/jjk.json` (sections `Spirits`, `Sorcerer`, `Catastrophe` and `Boss`): chances, distances, caps and turning off natural spawns of sorcerers, disasters or bosses. See the [Server Guide](Server-Guide).

## See also
- [World](World) · [Curses](Curses) · [Bosses](Bosses) · [Gestation](Gestation)
