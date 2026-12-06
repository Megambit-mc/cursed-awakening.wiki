# Cursed Energy

**Cursed energy (CE)** fuels everything: techniques, Arts, Reinforcement, defenses, summons and domains. It's shown in the HUD's CE bar, in your energy color.

## Your reserve
| | How it's calculated |
|---|---|
| **Max CE** | What you rolled at birth (200–300) + 25 per level + 50 per **Production** point (cap 20,000) |
| **Regeneration** | 0.5 + 0.05 per **Control** point + 0.2 per **Production** point, every second |
| **Full refill** | **Sleeping** through the night, or respawning after death |

- Some traits change your reserve: **Immense Reserve** ×2, **Simurian** ×2.5 and **body Heavenly Restriction** ×1.5. **Energy Heavenly Restriction** has no CE at all (see [Origins](Origins)).
- Food and items that give CE back: Onigiri +40, Dango +25, Sorcerer's Ration +15, Charged Fragment +30. The **Charged Amethyst Crystal** is a battery: it stores up to 200 and gives it back (see [Items](Items)).

## What an ability costs
**Cost = (base cost + 0.8% of your max CE) × Control discount (up to −40%) × Mastery (−3% per rank) × Effort × Zone**

- So an average ability costs **about 30–45 CE at every grade**.
- **Reinforcement**, **summons** with upkeep and **domains** also drain a little more per second the bigger your reserve. At Special Grade, regeneration no longer pays for everything on its own, unless you built heavily for energy.
- **Six Eyes**: everything costs half. **Great Output**: +20% cost. **Amethyst Catalyst**: your next ability costs half.
- The CE bar shows what the selected ability would cost, **in red** if you can't afford it.
- **Charging** (hold **V**): up to 3 s (less with Mastery), from ×1 to ×2 power.
- At 0 you get **energy burnout**: see [Burnout and Brain Damage](Burnout-and-Brain-Damage).

## Reinforcement (R)
You coat your body in energy. It scales with the **Reinforcement** stat.

| Gives you | Costs you |
|---|---|
| +20–100% speed, +30–200% jump, +2–10 damage and +10–250% damage, up to −30% damage taken, no fall damage. Moving doesn't use hunger | 4–8 CE/s (up to −75% with Control). With the full **Jujutsu High uniform**, −10% |

- It looks like the anime: **flames of your energy colour wrapped in black ink** (also on your arm in first person). Other players', sorcerer NPCs' and bosses' flames only show within your Sensing range; Heavenly Restriction only with Maki's Glasses on.
- 🆕 *1.8:* **natural regeneration** no longer costs hunger for health it doesn't actually heal, so taking small, constant damage no longer drains your food.
- With Reinforcement on you earn **20% more EXP** and can land a [Black Flash](Black-Flash).
- Running out of CE with it on: 3 s of energy burnout.

### Cursed energy flow
Reinforcement **starts out in your fists** and spreads as you learn:
| Stage | How it flows |
|---|---|
| **1 · Fists** | Only in your fists |
| **2 · Patchy** | Parts of your body, on and off |
| **3 · Whole body** | Your whole body |
| **4 · Contained** | Whole body, nothing wasted |

- Your **Control** sets the cap (10 / 30 / 70 to reach stages 2, 3 and 4) and **practice** fills it in: 5, 20 and 60 minutes of fighting with Reinforcement on.
- Lower stages give less speed, jump and damage reduction but cost less CE.
- Reaching a new stage makes your energy surge in rings up your body with the stage's name in kanji. Your stage, cap and practice bar show in **K → Stats**, under Energy.
- Sorcerer NPCs flow by grade; bosses are fully contained.

### Reinforced Mobility
🆕 *Coming in 1.8 · original (not from the source).* With **Reinforcement on** you move like the sorcerers in Shibuya, with no new keys. It comes with Reinforcement (every sorcerer has it) and shows in **K → Arts**.
| Move | How | Cost |
|---|---|---|
| **Dash** | Double-tap **W, A, S or D**: a short burst that way | 8 CE, 1 s between dashes |
| **Double jump** | Press **jump in mid-air** | 6 CE, once per jump |
| **Wall run** | In mid-air, keep **W** pressed next to a wall at your side: you run along it barely falling (1.5–3 s per jump). **Jump** kicks you off it and gives your double jump back; **crouch** or let go of W to drop | 3 CE/s |

- Everything is stronger with the **Reinforcement** stat and your **flow stage** (weaker at stage 1).
- It doesn't work while you can fly (creative or flight techniques, which use double jump to take off).
- 🆕 *1.8:* small **marks under the crosshair** show how long you can keep running on a wall, whether you still have your double jump and when your dash is ready. Turn them off in **K → Settings → Statuses** (*Mobility under crosshair*).

## CE Guard (hold B)
You raise an energy barrier in front of you.
- Blocks **40 to 75% of frontal damage** (120° cone) and costs **3 CE per point blocked**. You move 40% slower.
- Without CE it **breaks**: 3 s of energy burnout. Against **Rough Energy** it costs ×1.5.

**Order of defenses:** technique (Infinity) → CE Guard → Reinforcement. A domain's **sure-hit** skips the technique and the Guard (see [Domains](Domains)).

## Effort and Suppression
With **Alt + scroll** (or **↑ / ↓**) you choose how much strength you use, from 10 to 100%.
- Effort scales your body, Reinforcement, RCT and ability damage. CE cost is multiplied by (0.25 + 0.75 × Effort).
- It does **not** change your max health, Black Flash, Sensing or EXP.
- Holding back makes you feel **smaller** to other people's Sensing ([Perception](Perception)).

**Suppression** = Effort at **0%** (from Grade 3 with Control 30): your energy is hidden from anyone whose Sensing is equal to or lower than your Control. In exchange you can't use techniques, Arts or Reinforcement, your own Sensing is halved and it takes 1 s to reactivate when you come out.

## Cursed energy and damage
- Spirits of **Grade 2 and above resist physical damage**: G2 −75%, G1 −90%, Special Grade −95%.
- Counts as cursed energy: techniques, Arts, shikigami, cursed tools, bare-handed hits with Reinforcement and weapons with **Weapon Imbuing**.

## Energy color
At birth you roll one of 12 colors. It tints auras, projectiles, the Guard, the CE bar and what others perceive with Sensing. Change it in **K → Profile** for 100 stat points.

## See also
- [Progression](Progression) · [Jujutsu Arts](Jujutsu-Arts) · [Black Flash](Black-Flash)
- [Burnout and Brain Damage](Burnout-and-Brain-Damage) · [Perception](Perception) · [Controls](Controls)
